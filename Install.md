Use the following script to install stable Bloc in stable [Pharo](https://pharo.org/download):

```smalltalk
[ Metacello new
	baseline: 'Bloc';
	repository: 'github://pharo-graphics/Bloc:master/src';
	onConflictUseIncoming;
	ignoreImage;
	load ]
		on: MCMergeOrLoadWarning
		do: [ :warning | warning load ]
```

You can replace `master` by: 
* `dev` to work on the development branch
* `v2.0.0-alpha` to load a released version