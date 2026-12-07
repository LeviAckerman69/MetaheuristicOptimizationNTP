---
description: Understand the current constraints of the application.
---

# Known limitations

## Known limitations

* **Distances use canvas pixels.** Fitness has no real-world unit.
* **GA parameters are fixed.** Tournament size is 5. Inversion and scramble use 20% segments. Every child mutates, and replacement removes the worst solution.
* **Operators have equal probability.** The application does not weight or adapt operator selection.
* **Diversity is unmanaged.** The population can contain duplicate and equivalent tours.
* **Evolution uses the UI thread.** Large populations or town counts can reduce responsiveness.
* **Step logs grow quickly.** Each step stores four text permutations until saving.
* **Password hashing is unsuitable for production.** It uses one SHA-256 pass, a per-user salt, and a recovered numeric pepper. Use PBKDF2 or Argon2 instead.
* **The application is Windows-only.** It uses WPF.
