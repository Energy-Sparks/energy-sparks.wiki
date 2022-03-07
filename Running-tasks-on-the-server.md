## Running tasks on the servers

To run tasks on the server as the appropriate user with the right
environment, all tasks must be run with the bin/run_as_webapp wrapper.
e.g.:

```
cd current
sudo bin/run_as_webapp bundle exec rake ...
```