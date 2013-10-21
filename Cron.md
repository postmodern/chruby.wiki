chruby can be used to switch Rubies for specific cron jobs:

### crontab

    SHELL=/bin/bash
    PATH=/sbin:/bin:/usr/sbin:/usr/bin:/usr/local/sbin:/usr/local/bin
    MAILTO=root
    
    30 18 * * *   chruby-exec 1.9.3 -- /path/to/script
