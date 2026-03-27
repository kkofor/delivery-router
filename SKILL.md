---
name: delivery-router
description: >
  Winnipeg delivery route optimizer using Google Distance Matrix API.
  Supports pickup-before-delivery constraints, TSP exhaustive search,
  and geographic sanity checks. Use when planning multi-stop delivery
  routes with mixed pickup+delivery jobs.
metadata:
  {
    "openclaw": { "emoji": "🗺️" }
  }
---

# Delivery Router Skill

Route optimizer for multi-stop delivery jobs. Uses Google Distance Matrix API for real road distances, exhaustive TSP with pickup-before-delivery constraints, and geographic sanity checks.

## Requirements

- `GOOGLE_MAPS_API_KEY` environment variable must be set
- Python 3 available in shell

## Usage

Provide:
1. Current location (start point)
2. List of jobs — each job has:
   - `pickup` address (optional, if already picked up omit)
   - `deliver` address

The skill will output an optimized route with a Google Maps link.

## Rules

1. **Always use Google Distance Matrix API** — never use coordinate estimation
2. **Pickup before delivery constraint** — enforced for all jobs
3. **Geographic sanity check** — after algorithm output, verify no obvious backtracking
4. **Compare alternatives** — if top result has geographic issues, compare km vs next best option
5. **Deliver-only stops** — already-picked-up items have no pickup constraint
6. **No time window constraints** — pure distance optimization only
7. **Google Maps link** — deduplicate addresses before generating waypoints

## Core Script

```python
import urllib.request, urllib.parse, json, itertools, os

API_KEY = os.environ.get("GOOGLE_MAPS_API_KEY", "")

def get_distance_matrix(locations):
    origins = "|".join(urllib.parse.quote(l) for l in locations)
    destinations = "|".join(urllib.parse.quote(l) for l in locations)
    url = (f"https://maps.googleapis.com/maps/api/distancematrix/json"
           f"?origins={origins}&destinations={destinations}&mode=driving&key={API_KEY}")
    req = urllib.request.urlopen(url, timeout=15)
    data = json.loads(req.read())
    matrix = []
    for row in data['rows']:
        r = []
        for el in row['elements']:
            r.append(el['distance']['value'] if el['status'] == 'OK' else 999999)
        matrix.append(r)
    return matrix

def solve_tsp(matrix, n_stops, constraints):
    """
    constraints: list of (pickup_idx, deliver_idx) tuples (1-based, relative to stops list)
    Returns (best_distance_meters, best_route_indices)
    """
    stops = list(range(1, n_stops + 1))
    
    def valid(perm):
        p = list(perm)
        for pu, de in constraints:
            if p.index(pu) > p.index(de):
                return False
        return True
    
    best = None
    best_d = float('inf')
    for perm in itertools.permutations(stops):
        if not valid(perm):
            continue
        route = [0] + list(perm)
        d = sum(matrix[route[i]][route[i+1]] for i in range(len(route)-1))
        if d < best_d:
            best_d = d
            best = route
    return best_d, best

def make_maps_link(addresses):
    """Deduplicate and build Google Maps directions URL"""
    seen = []
    for a in addresses:
        if a not in seen:
            seen.append(a)
    base = "https://www.google.com/maps/dir/"
    return base + "/".join(urllib.parse.quote(a) for a in seen)
```

## Example

```python
locations = [
    "16 Steeprock Cove, Winnipeg, MB",   # 0: start
    "2747 Pembina Hwy, Winnipeg, MB",    # 1: pickup job A
    "501 Pandora Ave W, Winnipeg, MB",   # 2: deliver job A
    "155 Innovation Dr, Winnipeg, MB",   # 3: pickup job B
    "49 Crimson Way, Winnipeg, MB",      # 4: deliver job B
    "520 Lagimodiere Blvd, Winnipeg, MB",# 5: deliver only
]

matrix = get_distance_matrix(locations)

# constraints: (pickup_index, delivery_index) — must match locations array
constraints = [(1, 2), (3, 4)]  # job A: 1→2, job B: 3→4

best_d, best_route = solve_tsp(matrix, n_stops=5, constraints=constraints)

print(f"Total: {best_d/1000:.1f} km")
for i, idx in enumerate(best_route):
    print(f"  {i+1}. {locations[idx]}")

print(make_maps_link([locations[i] for i in best_route]))
```

## Sanity Check Protocol

After getting algorithm output:
1. Trace direction of travel (S→N, E→W, etc.) for each leg
2. Flag any leg that reverses direction significantly
3. If flagged: compute alternative route km and compare
4. Pick the route with fewer km (algorithm wins ties)
