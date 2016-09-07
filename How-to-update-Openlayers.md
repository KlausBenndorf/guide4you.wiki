As guide4you uses a custom version of the selectinteraction you have to choices here: Either rewrite guide4you in a way that it does not need multiple ol.interaction.Select, deselect and select methods OR you follow these steps:

1. Clone https://github.com/KlausBenndorf/ol3
2. Configure https://github.com/openlayers/ol3 as a remote named openlayers: `git remote add openlayers https://github.com/openlayers/ol3`
3. `git checkout g4u3`
4. `git fetch openlayers`
5. `git rebase tags/&lt;tag&gt; `(substitute &lt;tag&gt; for the version you want. i.e. v3.17.1)
6. Check if everything worked out fine: `make check`
7. `git checkout -b g4u3_&lt;tag&gt;`
8. `make distribute` (use cygwin if under windows)
9. add, commit & push
10. set the dependency `"openlayers"` to `"github:KlausBenndorf/ol3#g4u3_&lt;tag&gt;"` in the package.json of guide4you