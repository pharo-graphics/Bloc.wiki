Use the following script to install stable Bloc in stable [Pharo](https://pharo.org/download):

```smalltalk
Metacello new
	baseline: 'Bloc';
	repository: 'github://pharo-graphics/Bloc:master/src';
	load
```

You can replace `master` by: 
* `dev` to work on the development branch
* `v2.8.0` to load latest released version

Add this project to your Baseline with:

```Smalltalk
spec baseline: 'Bloc' with: [ spec repository: 'github://pharo-graphics/Bloc:v2.8.0/src' ].
```
