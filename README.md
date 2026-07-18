# Assignment-4-Heap-Data-Structures---Implementation-Analysis-and-Applications


- *Heapsort:* `Theta(n log n)` best/average/worst, confirmed empirically, no blow-up on sorted/reverse-sorted input, unlike Quicksort. Quicksort fastest in absolute terms (cache locality).
- *Priority Queue:* array-based max-heap + index map gives `O(log n)` insert/extract_max/increase-decrease_key/remove, `O(1)` is_empty/peek. Verified against a brute-force reference.
- *Scheduler:* naive aging underperforms static priority (domino effect); feasibility-aware aging (drop doomed tasks) roughly halves missed deadlines versus static. Reproducible across seeds.

**Run:** `pip install matplotlib` then `jupyter notebook Assignment_4.ipynb`, Run All. All outputs above are from an actual execution.
