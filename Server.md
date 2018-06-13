# Overview
Our server is hosted via AWS and is pointed to by https://seepluspl.us/ with SSL certification via [Let's Encrypt](https://letsencrypt.org/). Our app bundle (what is created when running `npm run build` in the frontend) is served via Apache web server. The server uses the [mod_wsgi package](https://modwsgi.readthedocs.io/en/develop/) to enable [WSGI](https://wsgi.readthedocs.io/en/latest/what.html) as a method of processing requests via our backend. For more information, please read our [backend documentation](https://github.com/StanfordCS194/SeePlusPlus/wiki/Backend).

# Server Structure
```bash
/
├── var
│   └── spp                      # scripts independent of WSGI
│       ├── lib                  # libraries required to run user programs
│       │   └── valgrind-3.11.0  # modified version of Valgrind
│       └── programs             # user programs will be temporary created and executed here, then removed
│           └── cli              # all programs run through the CLI script
└── usr
    └── bin
        └── wsgi_bin             # all top-level WSGI scripts that can be directly accessed via Apache
```

# Useful Tools
* `/var/spp/run_trace.sh`: Allows you to run programs that exist in `/var/spp/programs/cli`
* `/var/spp/lib/auto-everything.sh`: Make and install the modified version of Valgrind in `/var/spp/lib/valgrind-3.11.0`