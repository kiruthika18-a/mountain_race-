# Mountain Race Optimizer

## Approach

To solve this problem, I followed these steps:

1. **Climb Segments**
   - Traverse each hiker’s checkpoints
   - Identify segments where elevation is strictly increasing

2. **Compute Δh and Δt**
   - Δh = elevation gain
   - Δt = time taken

3. **Fatigue Model**
   - Split climb into 100m bands
   - Speed reduces by 0.9 for each band

4. **Effective Time**
   - Distribute Δt proportionally across bands
   - Adjust using fatigue

5. **Climb Rate**
   - rate = Δh / effective_time

6. **Score**
   - Maximum climb rate per hiker

7. **Final Result**
   - Return hiker with highest score
   - Tie → smallest index

---

## Time Complexity

O(total checkpoints)

---

## Example

Input:
Hiker 0, Hiker 1, Hiker 2

Output:
Winner: 2

---

## Additional Task

- Synthetic data generation implemented
- Stress testing performed
- Performance measured and visualized

---

## Code

import random
import time
import matplotlib.pyplot as plt


# =========================================================
# FATIGUE MODEL
# =========================================================
def effective_time(delta_h, delta_t):
    """
    Calculate fatigue-adjusted time.

    - Split climb into 100m bands
    - Each band speed reduces by 0.9
    - Time is distributed proportionally
    """

    # ✅ Safety check (professional touch)
    if delta_h == 0:
        return 0

    remaining_height = delta_h
    speed_factor = 1.0
    total_time = 0.0

    while remaining_height > 0:
        band_height = min(100, remaining_height)

        # distribute real time proportionally
        band_time = delta_t * (band_height / delta_h)

        # apply fatigue
        total_time += band_time / speed_factor

        speed_factor *= 0.9
        remaining_height -= band_height

    return total_time


# =========================================================
# MAIN LOGIC
# =========================================================
def best_hiker(hikers):
    """
    Returns index of hiker with highest effective climb rate
    """

    best_score = -1.0
    best_index = 0

    for i, hiker in enumerate(hikers):
        max_rate = 0.0
        j = 0

        while j < len(hiker) - 1:

            # skip non-climb segments
            if hiker[j+1][1] <= hiker[j][1]:
                j += 1
                continue

            start = j

            # find continuous climb segment
            while j+1 < len(hiker) and hiker[j+1][1] > hiker[j][1]:
                j += 1

            end = j

            dh = hiker[end][1] - hiker[start][1]
            dt = hiker[end][0] - hiker[start][0]

            if dh > 0 and dt > 0:
                eff_time = effective_time(dh, dt)
                rate = dh / eff_time
                max_rate = max(max_rate, rate)

            j += 1

        # ✅ tie → smallest index automatically preserved
        if max_rate > best_score:
            best_score = max_rate
            best_index = i

    return best_index


# =========================================================
# SYNTHETIC DATA GENERATION (Additional Task)
# =========================================================
def generate_hikers(num_hikers, max_points=20):
    hikers = []

    for _ in range(num_hikers):
        t, h = 0, 0
        track = []

        for _ in range(random.randint(5, max_points)):
            t += random.randint(1, 50)
            h += random.randint(-50, 120)
            h = max(0, h)
            track.append((t, h))

        hikers.append(track)

    return hikers


# =========================================================
# EXAMPLE TEST
# =========================================================
def run_example():
    print("\n=== Example Test ===")

    hikers = [
        [(0, 0), (10, 120), (30, 240), (40, 200), (60, 350)],
        [(0, 0), (20, 200), (40, 300), (60, 310)],
        [(0, 0), (10, 90), (20, 180), (30, 270), (40, 200), (50, 330)]
    ]

    winner = best_hiker(hikers)
    print("Winner:", winner, "(Expected: 2)")


# =========================================================
# PERFORMANCE TEST + VISUALIZATION
# =========================================================
def performance_test():
    print("\n=== Performance Test ===")

    sizes = [100, 1000, 5000, 10000]
    times = []

    for size in sizes:
        hikers = generate_hikers(size)

        start = time.perf_counter()
        best_hiker(hikers)
        elapsed = (time.perf_counter() - start) * 1000

        print(f"{size} hikers → {elapsed:.2f} ms")
        times.append(elapsed)

    # lightweight graph (fast)
    plt.figure()
    plt.plot(sizes, times, marker='o')
    plt.title("Performance Analysis")
    plt.xlabel("Number of Hikers")
    plt.ylabel("Execution Time (ms)")
    plt.grid()
    plt.show()


# =========================================================
# EDGE CASE TESTING
# =========================================================
def edge_cases():
    print("\n=== Edge Cases ===")

    print("Single Hiker:",
          best_hiker([[(0, 0), (10, 100)]]))

    print("No Climb:",
          best_hiker([[(0, 100), (10, 50)]]))

    print("Tie Case:",
          best_hiker([[(0, 0), (10, 100)],
                      [(0, 0), (10, 100)]]))


# =========================================================
# MAIN
# =========================================================
if __name__ == "__main__":
    run_example()
    performance_test()
    edge_cases()