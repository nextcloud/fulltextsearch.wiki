>     ./occ fulltextsearch:index

This is the main command used to index content.

>     ./occ fulltextsearch:stop

Because some indexing will be run as a background process, and to avoid conflict, you will need to stop others indexing process.


>     ./occ fulltextsearch:reset

Remove the index from the search platform.



>     ./occ fulltextsearch:live

If you don't want to wait for the next tick of the cron, run this process in a screen.
