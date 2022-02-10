## Comet Controls
Controls in Comet are light weight. In order to keep them lightweight, each control has only 1-2 readonly Constructor Parameters. These are passed in through the constructor.


### View

View is the base type for all UI in Comet. Views are composable and can have a Body. The body can be specified by the `[Body]` attribute, or by setting the Body Function;

Attribute: 

```cs
class MyView : View 
{
	[Body]
	View view() => new VStack{
		new Text("Hello World")
	};
}
```

Function:

```cs
class MyView : View
{
	public MyView()
	{
		Body = () => new VStack{
			new Text("Hello World")
		};
	}
}

```


<img src="Images/Controls/Views-ios.png" width="200" />


### Text

Text is used to display a string on the screen.

**Constructor Parameters**

| Name | Type | Description |
| --------------- | --------------- | --------------- |
| Value | String | The text value to be displayed |


Example: 

```cs
new Text("Hello World")
```


<img src="Images/Controls/Views-ios.png" width="200" />


### Button

A button is used to display a string on the screen.

**Constructor Parameters**

| Name | Type | Description |
| --------------- | --------------- | --------------- |
| Text | String | The text value to be displayed |
| Clicked | Action | The action that fires when clicked/tapped |


Example: 

```cs
new Button("Click me!",()=> Console.WriteLine("I was clicked"))
```

<img src="Images/Controls/Button-ios.png" width="200" />

### CheckBox

**Constructor Parameters**

| Name | Type | Description |
| --------------- | --------------- | --------------- |
| IsChecked | bool | Toggles the checked state |

Example: 

```cs
new CheckBox(true)
```

<img src="Images/Controls/CheckBox-ios.png" width="200" />


### DatePicker

A Datepicker.

**Constructor Parameters**

| Name | Type | Description |
| --------------- | --------------- | --------------- |
| Date | DateTime | The current value |
| MinimumDate | DateTime | The Minimum value |
| MaximumDate | DateTime | The Maximum value |


Example: 

```cs
new DatePicker(DateTime.Today)
```

<img src="Images/Controls/DatePicker-ios.png" width="200" />