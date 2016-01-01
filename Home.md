Welcome to the wiki for the JPS App Club "color calculator" demo app, which you can see in action [here](https://www.youtube.com/embed/uGAr68fsDmw)!

Consider this to be a reference material--a textbook on Android app development basics, if you would.
There are three pages in this wiki, covering the fundamentals of app development: the Home page which contains an overview, covering the Model-View-Controller model; *Creating the User Interface*, which looks at the **activity_calculate.xml** file; and *Controlling the View and Handling User Input*, which looks at the **CalculateActivity.java** file. 

Start with the overview below; if you have any questions, comments, or suggestions, feel free to contact us at jpsappclub@gmail.com!
# Overview: The MVC Model
The demo app project has a bunch of files in it, but we only really care about four of them. These are the **CalculateActivity.java**, **Color.java**, **ColorCalculator.java**, and **activity_calculate.xml** files. (The first three can be found at **ExampleApp/src/main/java/com/jpsappclub/exampleapp/**, while the last one can be found at **ExampleApp/app/src/main/res/layout/**.) These four files embody the Model-View-Controller model. How so? Let's take a look at a stripped-down version of them.
### CalculateActivity
    package com.jpsappclub.exampleapp;

    import ...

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

This is the sole controller of this app (called an `Activity` in Android, but note that the structure of Android is not quite an exact implementation of the MVC model--however, this is a complicated topic for a later time), and it controls a view (the view, rather, as this app only has one). You can also see that it uses a `Color` object, and calls a method of the `ColorCalculator` class. These two files make up the Model of the Model-View-Controller model (see those sections for more detail). 

When you add colors, you need to show the user the result--that is, display it on the view. The controller serves as a go-between for the model, where the logic of the color addition happens, and the view, which must display the result.

For an explanation of the full code of `CalculateActivity`, and how it controls the view and responds to user interaction/input, see the *Controlling the View and Handling User Input* page.

### activity_calculate
![XML code not shown](http://i.imgur.com/5OEgKww.png?1)

You'll notice that in **CalculateActivity.java**, there is a line that reads: `setContentView(R.id.activity_calculate);`
What this line is doing is hooking up `CalculateActivity`, a controller, to `activity_calculate`, which is the view of this app. The code of this file (not shown) defines user interface elements like text, images, and buttons, which are displayed to the user. And when it's hooked up to a controller, that controller can control what the view displays, as the name suggests. The view itself is created by XML code, but since XML is so simple and formulaic, Android Studio includes a drag-and-drop interface that automatically generates XML code for you. You can still edit the XML code yourself, and hard-code it, if you want. (See the *Creating the User Interface* page for more detail.)

### Color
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

This is a pretty simple, standard Java class. It represents a color (again, as the name implies--sensible naming skills are very useful in programming), and is used by `ColorCalculator` to do the main function of this app: "add" colors. Between these two files is where the real logic of the app gets done--that is, the Model of the MVC model.

### ColorCalculator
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

This is the true heart and soul of the app. Here is where colors are "added" together. You'll notice that the function `addColors` does a fair amount of calculations and such. It doesn't seem too harmful if you'd just put the definition of this function in **CalculateActivity.java**, and it probably wouldn't be. But with much bigger projects with more files and maybe 10, 20, even 50 complicated functions, things can get messy real fast.
<p>Overall, it's a bit difficult to clearly explain why you should use the MVC. There's really only one simple reason: for organization (or as some might put it, elegance). This is more of something you learn, and come to appreciate, through struggle (i.e. trying to create apps without using the MVC model, and possibly succeeding, but also running into a lot of frustration and pain and tears, and then finally starting to use the model and realizing what you've been missing in your life--speaking from experience). It's the sort of thing you wish people told you about earlier, so to save your future self a lot of pain, use the MVC model from the very moment you begin creating apps.</p>