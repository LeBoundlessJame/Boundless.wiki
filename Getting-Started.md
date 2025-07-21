To use this API, simply add the curse-maven snippet found in the dropdown menu of the files to your build.gradle like so:
(Below is just an example as the curseforge project is not yet up)
```build.gradle
dependencies {
    modImplementation "com.boundless:boundless:1.0.0"
}
```
You'll also want the mod's dependencies in your development environment / build.gradle:
For these, it will require both the dependencies block and the repositories block:
```build.gradle
repositories {
	mavenCentral()

	maven {
		url = "https://api.modrinth.com/maven"
	}

	maven {
		name "KosmX's maven"
		url 'https://maven.kosmx.dev/'
	}

	maven {
                url 'https://maven.azuredoom.com/mods'
        }

	maven {
		name = "FzzyMaven"
		url = uri("https://maven.fzzyhmstrs.me/")
	}
}```

```build.gradle
dependencies {
	modImplementation("dev.kosmx.player-anim:player-animation-lib-fabric:${project.player_anim}")
	modImplementation "mod.azure.azurelib:azurelib-fabric-${project.minecraft_version}:${project.azurelib_version}"
	modImplementation "maven.modrinth:aaa-particles:1.21-1.4.9-fabric"
	modImplementation "maven.modrinth:architectury-api:13.0.8+fabric"
	modImplementation "me.fzzyhmstrs:fzzy_config:${project.fzzy_config_version}"
}```