## Disk Space issues

1. `flyctl machines list` note the ID to your running machine, you need to connect to it as the Volume is mounted to it
1. `flyctl console --machine ${MACHINE_ID}`
1. `df -h` Check remaining disk space before cleanup
1. Run the following commands from the script below to clean up some caches
   ```shell
   #!/bin/bash
   
   RAILS_ENV=production /opt/mastodon/bin/tootctl accounts prune
   RAILS_ENV=production /opt/mastodon/bin/tootctl statuses remove --days 2
   RAILS_ENV=production /opt/mastodon/bin/tootctl media remove --days 2
   RAILS_ENV=production /opt/mastodon/bin/tootctl media remove-headers --include-follows --days 7
   RAILS_ENV=production /opt/mastodon/bin/tootctl preview_cards remove --days 2
   RAILS_ENV=production /opt/mastodon/bin/tootctl media remove-orphans
   ```

1. `df -h` Check disk space availability after cleanup