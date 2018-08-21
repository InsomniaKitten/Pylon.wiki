# @Mod

### Usage
The `@Mod` annotation is used by Pylon to generate the core information of your [Rift mod's metadata](https://github.com/DimensionalDevelopment/Rift/wiki/Making-mods-with-Rift#riftmod.json) at compile time. A compiled source can only ever contain one `@Mod` annotation, and the processor will log an error and not generate any metadata if this expectation is not met.

### Values
Within the `@Mod` annotation, you will find five parameters. Only two of these required, those being `id` and `version`. The rest is completely optional, however, a `name` will always be generated in the resulting `riftmod.json`. If the `name` is left empty in the annotation, it will default to the mod's `id`.

- **id**: The unique identifier of the mod
- **name**: The friendly name of the mod
- **version**: The semantic version of the mod
- ~~**side**~~: The physical side the mod should be loaded on*
- **authors**: The authors of the mod

###### *Rift currently does not have sided loading conditions for mods implemented, this is a placeholder for that eventuality

### Application
The `@Mod` annotation can be applied in two ways. Either to a class or to a package - via `package-info.java`. Applying to a package can be useful if you do not have a dedicated "main" mod class. Normally, having a main class would be relatively common, however, it is very easy to never need one when creating a Rift mod, as all event registration is handled with listener classes. If you do have a main class, however, this annotation can be applied to it - useful as a marker annotation to identify the core part of your mod. There is no difference based on what part of your source you decide to annotate, the `@Mod` annotation will always be parsed with no semantic dependency on its location.

```java
// MyRiftMod.java

package foo.bar;

import net.insomniakitten.pylon.annotation.Mod;

@Mod(id = "my_rift_mod", version = "2.0.0", authors = { "Minecraft Alex", "Minecraft Steve" })
public final class MyRiftMod {}
```

```java
// package-info.java

@Mod(id = "my_rift_mod_2", name = "My Rift Mod 2, Electric Boogaloo", version = "1.0.0", authors = "Minecraft Alex")
package foo.bar;

import net.insomniakitten.pylon.annotation.Mod;
```
# @Listener

## Usage

The `@Listener` annotation is used by Pylon to declare the annotated class as a listener class in your [Rift mod's metadata](https://github.com/DimensionalDevelopment/Rift/wiki/Making-mods-with-Rift#riftmod.json) at compile time. A source can contain as many listener classes as the heart desires, however, the processor will log an error and not generate any metadata if `@Listener` annotations are present in a source that contains no `@Mod` annotation. 

### Values

Within the `@Listener` annotation, you will find only 2 parameters, both of which are optional.

- **priority**: The loading priority of the listener class at runtime
- **side**: The physical side that the listener class should be loaded on

### Application

The `@Listener` annotation is applied to any class that implements listener interfaces. A listener interface can be any interface - further information can be found in [Rift's documentation](https://github.com/DimensionalDevelopment/Rift/wiki/Making-mods-with-Rift#listeners). Since a listener class is redundant if it implements no interfaces, Pylon will log a warning notifying you if you have a redundant `@Listener` annotation in your source. The `@Listener` annotation can also exist within the same class as your `@Mod` annotation.

```java
// MyRiftListener.java

package foo.bar;

import net.insomniakitten.pylon.annotation.Listener;
import net.insomniakitten.pylon.ref.Side;
import org.dimdev.riftloader.listener.InitializationListener;

@Listener(side = Side.CLIENT)
public final class MyRiftListener implements InitializationListener {
	@Override
	public void onInitialization() {}
}
```

```java
// MyRiftMod.java

package foo.bar;

import net.insomniakitten.pylon.annotation.Listener;
import net.insomniakitten.pylon.annotation.Mod;

@Mod(id = "my_rift_mod", version = "2.0.0", authors = { "Minecraft Alex", "Minecraft Steve" })
@Listener(priority = 1000) // Pylon will log a warning, as the listener implements no interfaces
public final class MyRiftMod {}
```