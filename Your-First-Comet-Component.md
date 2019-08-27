Comet favors an atomic architecture and customization via extensions. What that means is that your components ought to be fairly small, and you’ll customize them with extension methods that ready like a beautiful story.

```
[Body]
View body() => new VStack(){
	new Text(“Hello”)
		.FontSize(32)
		.Color(Color.Black),
	new Button(“Get Started”)
		.FontSize(24)
		.Background(Color.Black)
		.Color(Color.White)
		.Frame(320, 40)
};
```

## Model-View-Update

State in Comet is managed with the **Model-View-Update** pattern. A model state object is the source of truth. As anything updates the state of your view, Comet reacts by re-evaluating the View and Updating only what has changed. 

This differs from traditional MVVM with data binding in that data only flows 1 direction, from the state object to the view.

Let’s look at a simple example right from our template code:

```
public class CounterView : View
{
	readonly State<int> count = 0;

	[Body]
	View body() => new VStack(){
		new Text(()=>$”You have tapped {count.value} times.”),
		new Button(“Increment”, ()=>count.value++)
	};	
}	
```

The change to state in the Button action triggers the Body to re-evaluate. Because the Comet UI is not on the native UI thread, this is fast!
