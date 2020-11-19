Mod developers can use looot in a dev environment by adding a java dependency to their build.gradle scripts.

# Maven Repository
```groovy
repositories {
	// java repo to get looot from
	maven { url "https://cubicinterpolation.net/maven/" }
}

dependencies {
	compile fg.deobf("commoble.looot:${looot_branch}:${looot_version}")
}
```
Where
* `${looot_branch}` is e.g. e.g. `looot-1.16.4`
* `${looot_version}` is e.g. `1.0.0.0`

# Cursemaven Alternate Repository

Wyn Price's [Cursemaven](https://www.cursemaven.com/) can also be used to pull jars from curseforge into your dev environment:
```groovy
repositories {
	// java repo to get looot from
	maven { url "https://www.cursemaven.com" }
}

dependencies {
	compile fg.deobf("curse.maven:looot:${fileID}")
}
```
* Where `${fileID}` is the numerical ID from the end of a curseforge URL to the page for a specific mod file.
