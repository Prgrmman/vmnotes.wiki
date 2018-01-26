## My random investigations

The following starts in `migration/migration.c`


I'm interested in the MigrationState object:
* defined in `include/migration/migration.h`
* it contains a `QEMUFile *to_dst_file`. I'm just curious how information in this QEMU file is sent over.
* `QEMUFile` object is implemented in `migration/qemu-file.c`. As far as I can tell, this is just some wrapper around a data buffer. Not too interesting. What is interesting is that QEMUFiles are internally using iovecs (scatter/gather IO).
* There is this `QTAILQ_FOREACH` macro that would be worth looking over at some point

## Cursory Overview of code path (or at least what I was told to focus on). 
TODO: outline what's happening
* migration_thread()
  * qemu_savevm_state_pending()
    * goes into save_live_pending() depending on each SaveStateEntry found in `savevm_state.handlers`. There seem to be two functions that may be used as save_live_pending(): block_save_pending(), and ram_save_pending().
    * qemu_savevm_state_iterate()
      * ram_find_and_save_block()
        * find_dirty_block()
      * ram_save_host_page()
        * ram_save_target_page() (Saves one target page)
          * ram_save_page()
            * qemu_put_buffer() (sends the page?)


