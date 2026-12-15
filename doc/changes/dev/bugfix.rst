Fix multitaper inter-trial coherence in :func:`mne.time_frequency.tfr_array_multitaper`, which was summed over tapers instead of averaged and could exceed 1, by :newcontrib:`Sandeep Singh Rai`.
