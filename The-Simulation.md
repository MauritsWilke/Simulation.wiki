# The Simulation
The simulation is a canvas that renders everything that is happening in the simulation.\
The borders of the simulation are infinite, meaning that they wrap around causing animals to “teleport” to the other side.

## Options
Most of the simulation can be customised, by passing in an object with options you can change the base settings.
```js
{
	initPrey: 100,
	initPred: 10,
	mutationRate: 4,
	preyOptions: {},
	predatorOptions: {},

	canvas: {
		width: 100,
		height: 100,
		border: "none",
		colour: "#2c2f33",
		resize: true
	}
}
```
And then create the simulation:
```js
new Simulation(options)
```

