This page is very much under construction, and will grow as questions are asked and answered.

## CouchDb

1. **Futon is not working properly**. This is usually a browser issue: Futon only works properly in Firefox. Many features work fine in IE or Chrome but, if you experience problems, please try Firefox. In particular, if you decide to run the test suite in Futon, you should certainly use Firefox (and go into private browsing mode and turn off all browser caching.)
2. **Do I really need CouchDb 1.2?** Not for sending and receiving Hydra messages. This works fine in 1.1 and probably in earlier versions. But the ability to set up replication that retries indefinitely on failures, and restarts automatically after a service shutdown, only appeared in 1.1. The ability to automatically compact the database only came in 1.2. So more recent versions are much easier to work with.
