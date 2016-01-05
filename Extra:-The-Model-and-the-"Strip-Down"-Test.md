[REVISE LATER]

A major reason why the MVC model is so popular is because it makes your code easily reusable and portable (being able to convert your project to another platform, e.g. Android to iOS). By keeping the core of your app--the app-specific logic, like the color addition--in the model, which is typically free of platform-specific code (e.g. `findViewById` which is exclusive to Android), you can easily port it to another platform. It's just a matter of changing the syntax to the language of the new platform. The view and controller are a different story though, as they have virtually all of the platform-specific code, but they're not the essence of your app, so they're pretty cheap to rebuild for a new platform.

Because of this, an easy test to see if your app uses the MVC pattern is the "strip-down" test: how easily can you strip your code down into the logic behind the fundamental functionality of your app? 

For example, take these two files:

##Foo.java
```java
public class Foo {
    public static String foo() {
        return "Foo";
    }
}
```

##BarActivity.java
```java
public class BarActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_bar); // activity_bar.xml is not shown

        findViewById(R.id.button).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                ((TextView) findViewById(R.id.textView)).setText(Foo.foo());
            }
        });
    }
}
```

These two files make up a simple app with a text view and a button that, when clicked, changes the text of the text view to "Foo". Here, `Foo` would be the model, `BarActivity` would be the controller, and `activity_bar` (not shown) would be the view. To strip it down, all you need to do is remove everything except the `Foo` class. 

Now, if you wanted to port this to iOS, here would be the result:

##Foo.swift
```swift
public class Foo {
    public static func foo() -> String {
        return "Foo"
    }
}
```

##BarViewController.swift
```swift
class BarViewController: UIViewController {
    // Not shown: Main.storyboard

    @IBOutlet var label: UILabel!    
  
    @IBAction func onClick(sender: AnyObject) {
        label.text = Foo.foo()
    }

    override func viewDidLoad() {
        super.viewDidLoad()
    }
}
```

`BarViewController` and `BarActivity` are pretty different, aren't they? This is because the iOS platform does views differently from Android, which is to be expected. Things like `findViewById` and `IBOutlet` are platform-specific code. But `Foo` doesn't look very different, because it's just a quick syntax change. Because the main logic of the app is in the model, largely independent of the platform, it's easy to port and reuse. To strip this app down, all you'd need to do is remove all the files except *Foo.java*/*Foo.swift*, so it passes the strip-down test. 

For this example, if you'd simply defined `foo` in `BarActivity` and tried to port it, that wouldn't really be any harder. But imagine if `Foo` was something much more complicated than just one function that returns a string, something with hundreds of lines of code. Maybe it's a collection of a dozen or so related functions. If that'd been scattered all across the app, that would've been a pain porting it to another platform, but because it's all in one place (the model), it's just a matter of changing the syntax.

This is a bit easier to understand once you start getting into making more complicated apps, and get experience with several different platforms. Again, it's a little difficult to understand the usefulness of the MVC pattern if you haven't struggled without it first. But it's best to get started using it, to save yourself a lot of frustration.