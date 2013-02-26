Note, that this benchmarks are NOT fine. But those are enougth for some interesting conclusions:

1. v8 is really fast, if JS properly optimized
2. C libraries doesn't means "much faster"
3. Not all binary bindings are as cheap as you expect
4. Creating objects is not always cheap.
5. Passing objects to language core from external bindings can trash speed of native parser.

User data (7.2 mb, data.yml) https://gist.github.com/anonymous/5028302


js-yaml:

```bash
time node -e "var yaml=require('js-yaml'), text=require('fs').readFileSync('data.yml', 'utf-8'); yaml.load(text);"

real	0m0.984s
user	0m0.940s
sys	0m0.040s
```

node.js with libyaml bindings:

```bash
time node -e "require('libyaml').readFileSync('data.yml');"

real	0m3.424s
user	0m3.300s
sys	0m0.136s
```

python with libyaml:

```bash
time python -c "import yaml; from yaml import CLoader as Loader; yaml.load(open('data.yml'),Loader=Loader)"

real	0m5.530s
user	0m5.268s
sys	0m0.212s
```

perl with libyaml:

```bash
time perl -MYAML::XS -e 'YAML::XS::LoadFile "data.yml"'

real	0m0.484s
user	0m0.456s
sys	0m0.024s
```

php with libyaml:

```bash
time php -r 'yaml_parse_file("/Users/olegchiruhin/Documents/data.yml");'

0,49s user 
0,04s system 
99% cpu 
0,537 total
```

ruby 2.0 with libyaml:

```bash
time ruby -r psych -e "Psych.load_file 'purge.yml'"
ruby -r psych -e "Psych.load_file 'purge.yml'"

6.34s user
0.09s system
99% cpu
6.494 total
```

ruby 2.0 with syck (another parser with bindings):

```bash
time ruby -r syck -e "Syck.load_file('purge.yml')"                          
ruby -r syck -e "Syck.load_file('purge.yml')"

0.87s user
0.02s system
96% cpu
0.920 total
```

---

JSON node.js (just for reference)

```bash
time node -e "var text=require('fs').readFileSync('data.json', 'utf-8'); JSON.parse(text);"

real	0m0.265s
user	0m0.152s
sys	0m0.040s
```