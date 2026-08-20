Title: feat(tx): add ISR profiling (cycle-based) and minor buffer fixes

This PR adds lightweight ISR profiling for the TX path and a couple of
small safety fixes around the TX bit buffer.

Summary
- Add optional ISR profiling (enabled with TX_ISR_PROFILING) using the
  CPU cycle counter (CCOUNT). The profiling collects last/max/count cycles
  and provides helper functions `tx_ad9851_get_isr_stats` and
  `tx_ad9851_print_isr_stats` to read/print the numbers from task context.
- Make `tx_bit_buffer` explicit `uint8_t` and fix the `memset` call to use
  byte count (`TX_BIT_BUFFER_SIZE * sizeof(tx_bit_buffer[0])`).

Why
- The TX ISR performs a non-trivial amount of work (bit-banging the AD9851
  control lines). Before any optimization or architectural change (RMT/SPI),
  we need data about how long the ISR actually takes on target hardware.
  CCOUNT-based profiling provides a cheap, low-overhead way to measure that.

Testing
1. Enable profiling temporarily (debug build): define `TX_ISR_PROFILING` in
   tx_ad9851.c or pass it via build flags.
2. Build/flash the firmware and perform several TX operations.
3. Call `tx_ad9851_print_isr_stats()` from task context (or add a simple
   debug task) to print count/last/max cycles and approximate microseconds.
4. Compare `max_us` to `BIT_DURATION_US` (for 300 baud ~3333 us). If ISR
   execution approaches the bit duration, consider moving bit-banging out of
   ISR or using hardware peripherals.

Notes
- Profiling uses `rsr CCOUNT` (Xtensa). For non-Xtensa targets you'll need
  to switch to `esp_timer_get_time()` or appropriate cycle counter.
- Keep `TX_ISR_PROFILING` off in production builds.
