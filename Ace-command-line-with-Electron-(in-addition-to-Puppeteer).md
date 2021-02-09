# Install Ace command line tool:

* `sudo npm --global install electron@^11 --unsafe-perm=true`
* `sudo npm --global install @daisy/ace@next --unsafe-perm=true`

# Check installed Ace executables:

* `ace -v` (e.g. `1.2.0-beta.13`)
* `ace-http -v` (e.g. `1.2.0-beta.13`)
* `ace-electron -v` (e.g. `1.2.0-beta.13`)

# Check Ace Electron executables:

* `which ace-electron` (e.g. `/usr/local/bin/ace-electron`)
* `cat /usr/local/bin/ace-electron`, should be:

```
#!/usr/bin/env node

require('@daisy/ace-axe-runner-electron/bin/ace');
```

# Run Ace command line:

* `ace -V /PATH/TO/EPUB`
* `ace-electron -V /PATH/TO/EPUB`
