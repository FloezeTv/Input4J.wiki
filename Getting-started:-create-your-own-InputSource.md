To have a start at defining you own `InputSource`, you can look at the following code.  
It has multiple comments that explain the different steps to you.  
It extends the `InputSourceImpl` class, because it has some basic logic, but explains what you would need to do differently if you don't want that logic.

This example however has no real input, it justs pretends the input is a configured value with a multiplier, but it should give you a place to start.

```java
import java.util.ArrayList;

import tv.floeze.Input4J.InputConfiguration;
import tv.floeze.Input4J.InputMap;
import tv.floeze.Input4J.InputSource;
import tv.floeze.Input4J.InputSourceBuilder;
import tv.floeze.Input4J.InputSourceImpl;
import tv.floeze.Input4J.SourceConfiguration;

// Define your InpuitSource.
// It is easiest to extend InputSourceImpl, but if you don't want to have that additional logic, you can also only implement InputSource.
public class ExampleInputSource extends InputSourceImpl {

	// We define a Builder that builds the InputSource; it has to extend InputSourceBuilder.
	public static final class Builder extends InputSourceBuilder {

		// A builder stores all the options a InputSource needs when being created.
		// For this example, we will specify a multiplier.
		private double multiplier;

		// The Builder can get its options through the constructor...
		public Builder(double multiplier) {
			this.multiplier = multiplier;
		}

		// or specify setters.
		public Builder setMultiplier(double multiplier) {
			this.multiplier = multiplier;
			return this;
		}

		// A builder has to override the InputSourceBuilder#build() method and return a newly created InputSource.
		@Override
		protected InputSource build() {
			return new ExampleInputSource(multiplier);
		}

	}

	// We define a config class that stores the config for our InputSource.
	// A InputSource can have multiple different config classes, but all have to implement SourceConfiguration.
	private static final class Config implements SourceConfiguration {

		// A config should have all its values public, so that Jackson can (de-)serialize them.
		public short value;

		// A config should have an empty constructor, so that Jackson can deserialize the Object.
		@SuppressWarnings("unused")
		private Config() {
		}

		// You can create other constructors that take values.
		public Config(short value) {
			this.value = value;
		}

		// You should override the equals method, so that the InputConfiguration can successfully be cleaned.
		@Override
		public boolean equals(Object obj) {
			if (this == obj)
				return true;
			if (obj == null)
				return false;
			if (getClass() != obj.getClass())
				return false;
			Config other = (Config) obj;
			return value == other.value;
		}

	}

	// An InputSource can have fields that store information.
	private final double multiplier;

	// An InputSource should have a private constructor, so that it can only be created using the Builder.
	private ExampleInputSource(double multiplier) {
		this.multiplier = multiplier;
	}

	// A InputSource should have methods to enable it.
	// If your InputSource only implements InputSource, you have to use InputSource#enable().
	@Override
	protected boolean handleEnable() {
		// If you don't need to do anything to enable it, just return true here.
		// If your InputSource couldn't be enabled, return false;
		return true;
	}

	// A InputSource should have methods to disable it.
	// If your InputSource only implements InputSource, you have to use InputSource#disable().
	@Override
	protected boolean handleDisable() {
		// If you don't need to do anything to disable it, just return true here.
		// If your InputSource couldn't be disabled, return false;
		return true;
	}

	// This is the main part of an InputSource.
	// If your InputSource only implements InputSource, you have to use InputSource#update(), but keep in mind, that you have to check if your InputSource is enabled yourself.
	@Override
	protected <T> void handleUpdate(InputMap<T> map, InputConfiguration<T> config) {
		// Iterate over the configurations for all players.
		config.forEach(getClass(), (player, playerConfiguration) -> {
			// Iterate over all identifiers.
			playerConfiguration.forEach((identifier, sourceConfigurations) -> {
				// Iterate over all your configs.
				sourceConfigurations.forEach(sourceConfiguration -> {
					// You should check if the sourceConfiguration is an instance of your specified config.
					// If you have multiple configs, you can check here if it is an instance of another class.
					if (sourceConfiguration instanceof Config) {
						// Cast the config to your class.
						Config c = (Config) sourceConfiguration;
						// Set the input wit the identifier "identifier" for the player "player".
						// A real InputSource would poll the input medium using the config, but we will just set it to the value specified in the config.
						map.set(player, identifier, (short) (c.value * multiplier));
					}
				});
			});
		});
	}

	// A InputSource should have methods to temporarily save all inputs in order to later check if something changed in InputSource#setInput().
	// If your InputSource only implements InputSource, you have to use InputSource#saveInputs().
	@Override
	protected void handleSaveInputs() {
		// This example InputSource does not save any inputs, because it has no device to get input from.
		// In this example, we pretend that a new input will always be set.
		// Your InputSource however should save the current state of raw input here.
	}

	// A InputSource should have methods to check if a raw input changed relative to the last temporary save in InputSource#setInput().
	// If your InputSource only implements InputSource, you have to use InputSource#setInput().
	@Override
	protected <T> boolean handleSetInput(int player, T name, short value, InputConfiguration<T> config) {
		// Normally you would check the current raw inputs and compare them to the saved raw inputs.
		// If the change is big enough, you would add the input to the InputConfiguration.
		// For this example however, we assume we would always have a change and set the input.
		config.getConfiguration(player, getClass())// Get the configuration for the specified player and this InputSource.
				.computeIfAbsent(name, n -> new ArrayList<SourceConfiguration>())// If the list of configurations for this player and this InputSource is empty, create a new one. If you need it, you could prefill it here.
				.add(new Config(value)); // Add a new config.
		return true; // Return true, because a input has been set.
	}

}

```