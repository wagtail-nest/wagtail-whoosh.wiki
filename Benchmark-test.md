I found code in this project https://github.com/noripyt/wagtail-search-benchmark can help

So I imported it to the `tests.project` and it has Django command for us to use

```python
export DJANGO_SETTINGS_MODULE=tests.benchmark_settings
./manage.py benchmark
```

### What I found

I run the command on my MBP and found `ngram` have influence on the `index` operation

And `PROCS`, `MEMORY` have no effect. (maybe that is because the data is still not `huge`?)

### Data

```
################################################################################
#    'default': {
#        'BACKEND': 'wagtail_whoosh.backend',
#        'PATH': 'test_search_index',
#        'NGRAM_LENGTH': (2, 4),
#    },
################################################################################

(wagtail-whoosh) ➜  wagtail-whoosh git:(features/benchmark) ✗ ./manage.py benchmark
Testing with 1 articles:
Update index                   default          70.18 ms         30 runs
Unsorted autocomplete          default           9.95 ms        300 runs
Sorted autocomplete            default           9.25 ms        300 runs
Unsorted search                default          11.50 ms        300 runs
Sorted search                  default          10.96 ms        300 runs

Testing with 5 articles:
Update index                   default         166.69 ms         30 runs
Unsorted autocomplete          default           9.11 ms        300 runs
Sorted autocomplete            default           9.33 ms        300 runs
Unsorted search                default          13.80 ms        300 runs
Sorted search                  default          14.29 ms        300 runs

Testing with 25 articles:
Update index                   default         600.82 ms          3 runs
Unsorted autocomplete          default          11.02 ms        300 runs
Sorted autocomplete            default          10.55 ms        300 runs
Unsorted search                default          14.97 ms        300 runs
Sorted search                  default          15.58 ms        300 runs

Testing with 125 articles:
Update index                   default            2.47 s          3 runs
Unsorted autocomplete          default          14.30 ms        300 runs
Sorted autocomplete            default          13.97 ms        300 runs
Unsorted search                default          18.32 ms        300 runs
Sorted search                  default          19.22 ms        300 runs


################################################################################
#    'default': {
#        'BACKEND': 'wagtail_whoosh.backend',
#        'PATH': 'test_search_index',
#    },
################################################################################

(wagtail-whoosh) ➜  wagtail-whoosh git:(features/benchmark) ✗ ./manage.py benchmark
Testing with 1 articles:
Update index                   default         141.78 ms         30 runs
Unsorted autocomplete          default           9.93 ms        300 runs
Sorted autocomplete            default           9.56 ms        300 runs
Unsorted search                default          10.23 ms        300 runs
Sorted search                  default          10.08 ms        300 runs

Testing with 5 articles:
Update index                   default         341.19 ms          3 runs
Unsorted autocomplete          default           9.98 ms        300 runs
Sorted autocomplete            default           9.86 ms        300 runs
Unsorted search                default          10.59 ms        300 runs
Sorted search                  default          10.40 ms        300 runs

Testing with 25 articles:
Update index                   default            1.01 s          3 runs
Unsorted autocomplete          default          11.42 ms        300 runs
Sorted autocomplete            default          11.29 ms        300 runs
Unsorted search                default          11.81 ms        300 runs
Sorted search                  default          11.40 ms        300 runs

################################################################################
#    'default': {
#        'BACKEND': 'wagtail_whoosh.backend',
#        'PATH': 'test_search_index',
#        'PROCS': 2,
#        'MEMORY': 1024,
#    },
################################################################################

(wagtail-whoosh) ➜  wagtail-whoosh git:(features/benchmark) ✗ ./manage.py benchmark
Testing with 1 articles:
Update index                   default         180.15 ms         30 runs
Unsorted autocomplete          default           9.60 ms        300 runs
Sorted autocomplete            default           9.47 ms        300 runs
Unsorted search                default          10.66 ms        300 runs
Sorted search                  default          10.75 ms        300 runs

Testing with 5 articles:
Update index                   default         349.35 ms          3 runs
Unsorted autocomplete          default          10.13 ms        300 runs
Sorted autocomplete            default           9.08 ms        300 runs
Unsorted search                default          11.08 ms        300 runs
Sorted search                  default          10.74 ms        300 runs

Testing with 25 articles:
Update index                   default            1.33 s          3 runs
Unsorted autocomplete          default          11.23 ms        300 runs
Sorted autocomplete            default          11.59 ms        300 runs
Unsorted search                default          12.06 ms        300 runs
Sorted search                  default          12.32 ms        300 runs
```
