## Resources

[understanding tail queues](https://www.systutorials.com/docs/linux/man/3-queue/)

## My random investigations

The following starts in `migration/migration.c`


I'm interested in the MigrationState object:
* defined in `include/migration/migration.h`
* `QEMUFile` object is implemented in `migration/qemu-file.c`. As far as I can tell, this is just some wrapper around a data buffer. This object can be configured to use an iovec buffer or an in place buffer (`f->buf`). What is very interesting is the ops struct found in every QEMUFile. This contains an abstracted API for file operations. After looking at the code path from migration, I am lead to believe that the `f->ops->writev_buffer(..)` is set to `channel_writev_buffer(..)`, which I guess to be an abstraction around a socket.
* There is this `QTAILQ_FOREACH` macro that would be worth looking over at some point

## Cursory Overview of code path (or at least what I was told to focus on). 
TODO: outline what's happening
* migration_thread()
  * qemu_savevm_state_pending()
  * qemu_savevm_state_iterate()
    * ram_find_and_save_block()
      * find_dirty_block()
      * ram_save_host_page()
        * ram_save_target_page() (Saves one target page)
          * ram_save_page()
            * qemu_put_buffer() (sends the page?)


`qemu_savevm_state_pending(..)`: Estimates how much is "left" that is pre-copiable and post-copiable.
Goes into save_live_pending() depending on each SaveStateEntry found in `savevm_state.handlers`. There seem to be two functions that may be used as save_live_pending(): block_save_pending(), and ram_save_pending().

`qemu_savevm_state_iterate(..)`: at this time, I am going to guess that this is dealing strictly with "vm_state". After looking closer, I can only guess the vmstate is broken up into sections, with each section being transferred with a header, body, and footer (more info in migration/savevm.c). The function that saves the body of the vmstate is invoked with `se->ops->save_live_iterate(f, se->opaque)`, where I guess "se" to be a section from the various `savevm_state.handlers`. For RAM, defined in migration/ram.c, the save_live_iterate op is set to ram_save_iterate.

`ram_save_iterate(..)`: this function is invoked when dealing with RAM state. I haven't really looked at the body yet, but this function calls ram_find_and_save_block.

`ram_find_and_save_block(..)`:  Finds a dirty page and sends it to dst_file (destination). What's strange is that is uses pss (page search status) struct and assigns it the block of the last_seen_block. But then immediately after, it just assigns this field as the head of the ram block list. This function breaks up into two parts, the part that finds the dirty block, and the part that saves/sends the corresponding dirty pages. The part that "finds" the pages first checks for queued pages, and failing that, just tries to find something that is dirty by calling `find_dirty_block`. This process will loop until there are no more found pages, or the again variable is set to false. Pages are sent with a call to `ram_save_host_page`.

`find_dirty_block`:

`ram_save_host_page`:




