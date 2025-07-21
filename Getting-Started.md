To use this API, simply add the curse-maven snippet found in the dropdown menu of the files to your build.gradle like so:
<img width="1180" height="540" alt="image" src="https://github.com/user-attachments/assets/109e9cc5-ba39-4d42-b147-1ac57073bb37" />

```build.gradle
dependencies {
    modImplementation "curse.maven:boundless-api-1310831:6792951" // example
}

repositories {
	mavenCentral()

        // NOTE: This line especially is important, otherwise it won't be able to find the API!
        maven { url "https://cursemaven.com" }
}
```

You'll also want the mod's dependencies in your development environment / build.gradle:
For these, it will require both the dependencies block and the repositories block:
```build.gradle
repositories {
	mavenCentral()

        // NOTE: This line especially is important, otherwise it won't be able to find the API!
        maven { url "https://cursemaven.com" }

	maven { url = "https://api.modrinth.com/maven"}
	maven { url 'https://maven.azuredoom.com/mods' }

	maven {
	    name "KosmX's maven"
            url 'https://maven.kosmx.dev/'
	}

	maven {
	    name = "FzzyMaven"
	    url = uri("https://maven.fzzyhmstrs.me/")
	}
}

dependencies {
        modImplementation "curse.maven:boundless-api-1310831:6792951" // example, same as up above

	modImplementation("dev.kosmx.player-anim:player-animation-lib-fabric:${project.player_anim}")
	modImplementation "mod.azure.azurelib:azurelib-fabric-${project.minecraft_version}:${project.azurelib_version}"
	modImplementation "maven.modrinth:aaa-particles:1.21-1.4.9-fabric"
	modImplementation "maven.modrinth:architectury-api:13.0.8+fabric"
	modImplementation "me.fzzyhmstrs:fzzy_config:${project.fzzy_config_version}"
}
```

For the project.version variables, these are declared in your gradle.properties. Here's an example of my gradle.properties setup for the boundless heroes addon:
```gradle.properties
# Fabric Properties
minecraft_version=1.21.1
yarn_mappings=1.21.1+build.3
loader_version=0.16.14
loom_version=1.11-SNAPSHOT

# Mod Properties
mod_version=1.0.0
maven_group=com.boundess_heroes
archives_base_name=boundless_heroes

# Dependencies
fabric_version=0.115.1+1.21.1
player_anim=2.0.1+1.21.1
azurelib_version=3.0.8
fzzy_config_version=0.7.1+1.21
```