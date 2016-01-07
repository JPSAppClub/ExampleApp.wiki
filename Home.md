Welcome to the wiki for the JPS App Club "color calculator" demo app, which you can see in action [here](https://www.youtube.com/watch?v=uGAr68fsDmw)!

Consider this to be a reference material--a textbook on Android app development basics, if you would.
There are four pages in this wiki, covering the fundamentals of app development: 
- *Home*: the Model-View-Controller (MVC) design pattern and overview of the app
- *Creating the User Interface*: looking at **activity_calculate.xml**
- *Controlling the View and Handling User Input:* looking at **CalculateActivity.java**
- Extra: discussing the advantages of the MVC more in-depth

Start below; if you have any questions, comments, or suggestions, feel free to contact us at jpsappclub@gmail.com!
# Introduction to the MVC Pattern
The traditional, tried and tested design pattern used in app development is the Model-View-Controller pattern. It's a certain way to construct your app, and it's pretty popular because it's an elegant and organized structure that helps makes your code more reusable. It consists of three parts: 
- the Model: the "core" of the app, where most logic/computing takes place
- the View: what the user sees, a visual representation of the Model
- the Controller: the glue between the two

The MVC pattern says that the Model and View can't interact with each other, so the Controller acts as a go-between, helping to pass information between the two. The Controller can change what the View displays, as well as change the state of the Model. It's also responsible for handling (responding to) the user input (when the user interactions with the View), and passing that input onto the Model, if necessary.

Android is not an exact implementation of the MVC pattern--nothing is, really. There are slight differences, but that's a complicated topic for a later time. Nevertheless, Android does exhibit the basic concept of the MVC pattern. This app demonstrates a simple implementation of it.

# Overview
The demo app project has a bunch of files in it, but we only really care about four of them:
- **CalculateActivity.java** (found at **ExampleApp/src/main/java/com/jpsappclub/exampleapp/**)
- **Color.java** (same place)
- **ColorCalculator.java** (same place)
- **activity_calculate.xml** (found at **ExampleApp/app/src/main/res/layout/**)

Let's take a look at a stripped-down version of them first.
### CalculateActivity

```java
package com.jpsappclub.exampleapp;

// Import statements have been omitted.

public class CalculateActivity extends AppCompatActivity {
    // Variables here have been omitted.

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_calculate);

        // Code here has been omitted.

        // The following code has been simplified. This is not valid Java code.
        button.onClick {
            final Color result = ColorCalculator.addColors(selectedColors);
            resultView.setBackgroundColor(result);
        }
    }
}
```
This is an Android `Activity`, which is an approximate equivalent to the Controller of the MVC pattern. It's actually the sole controller of this app, and it controls a view (the view, rather, as this app only has one). You can also see that it uses a `Color` object, and calls a method of the `ColorCalculator` class. These two files make up the Model of the Model-View-Controller pattern (see those sections for more detail). 

When you add colors, you need to show the user the result--that is, display it on the view. The color addition logic happens in the Model, and the result must be displayed in the View, so the Controller must pass the information between them. It does so after it calls `addColors` by setting the background color of the result view to the resulting color.

(For an explanation of the full code of `CalculateActivity`, and how it controls the view and responds to user interaction/input, see the *Controlling the View and Handling User Input* page.)

### activity_calculate
![XML code not shown](http://i.imgur.com/5OEgKww.png?1)

You'll notice that in **CalculateActivity.java**, there is a line that reads: `setContentView(R.id.activity_calculate);`
What this line is doing is hooking up `CalculateActivity`, a controller, to `activity_calculate`, which is the view of this app. The code of this file (not shown) defines user interface elements like text, images, and buttons, which are displayed to the user. The view itself is created by XML code, but since XML is so simple and formulaic, Android Studio includes a drag-and-drop interface that automatically generates XML code for you. You can still edit the XML code yourself, and hard-code it, if you want. (See the *Creating the User Interface* page for more detail.)

### Color
```java
package com.jpsappclub.exampleapp;

public class Color {
    public static Color redColor = new Color(255, 0, 0);
    public static Color greenColor = new Color(0, 255, 0);
    public static Color blueColor = new Color(0, 0, 255);
    public static Color yellowColor = new Color(255, 255, 0);
    public static Color cyanColor = new Color(0, 255, 255);
    public static Color pinkColor = new Color(255, 0, 255);

    private int red = 0;
    private int green = 0;
    private int blue = 0;

    public Color(int red, int green, int blue) {
        this.red = red;
        this.green = green;
        this.blue = blue;
    }

    public int getRed() {
        return red;
    }

    public int getGreen() {
        return green;
    }

    public int getBlue() {
        return blue;
    }
}
```
This is a pretty simple, standard Java class. It represents a color (again, as the name implies--sensible naming skills are very useful in programming), and is used by `ColorCalculator` to do the main function of this app: "add" colors. Between these two files is where the real logic of the app gets done--that is, the Model of the MVC pattern.

### ColorCalculator
```java
package com.jpsappclub.exampleapp;

import java.util.ArrayList;

public class ColorCalculator {
    public static Color addColors(ArrayList<Color> colors) {
        int redValue = 0;
        int greenValue = 0;
        int blueValue = 0;
        for (int c = 0; c < colors.size(); c++) {
            final Color color = colors.get(c);
            redValue += color.getRed();
            greenValue += color.getGreen();
            blueValue += color.getBlue();
        }

        redValue /= colors.size();
        greenValue /= colors.size();
        blueValue /= colors.size();
        return new Color(redValue, greenValue, blueValue);
    }
}
```
This is the true heart and soul of the app. Here is where colors are "added" together. You'll notice that the function `addColors` does a fair amount of calculations and such. It doesn't seem too harmful if you'd just put the definition of this function in **CalculateActivity.java**, and it probably wouldn't be. But with much bigger projects with more files and maybe 10, 20, even 50 complicated functions, things can get messy real fast.

#Recap
<ul>
  <li>The MVC design pattern is a certain way of constructing an app
    <ul>
      <li>Model: the "core" of the app where the main logic/computing is</li>
      <li>View: what the user sees</li>
      <li>Controller: the go-between for the Model and the View, can change both the Model and the View, and responds to the user interacting with the View</li>
    </ul>
  </li>
</ul>

Overall, it's a bit difficult to clearly explain the MVC, and why you should use the MVC. It makes your project more organized and elegant, as well as more flexible, reusable, and portable. But this is more of something you learn, and come to appreciate, through struggle (i.e. trying to create apps without using the MVC pattern, and possibly succeeding, but also running into a lot of frustration and pain and tears, and then finally starting to use the pattern and realizing what you've been missing in your life--speaking from experience). It's the sort of thing you wish people told you about earlier, so to save your future self a lot of pain, use the MVC pattern from the very moment you begin creating apps.