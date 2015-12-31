The demo app project has a bunch of files in it, but we only really care about four of them. These are the `CalculateActivity.java`, `Color.java`, `ColorCalculator.java`, and `activity_calculate.xml` files. (The first three can be found at `ExampleApp/src/main/java/com/jpsappclub/exampleapp/`, while the last one can be found at `ExampleApp/app/src/main/res/layout/`.) These four files embody the Model-View-Controller model. How so? Let's take a look at a stripped-down version of them.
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
        }
    }`/

### activity_calculate
![XML code not shown](http://i.imgur.com/vNsEo6n.png?1)

You'll notice that in `CalculateActivity.java`, there is a line that reads: `setContentView(R.id.activity_calculate);`
What this line is doing is hooking up `CalculateActivity`, a controller, to `activity_calculate`, which is a view (the sole view of this app). The code of this file (not shown) defines user interface elements like text, images, and buttons, which are displayed to the user. And when it's hooked up to a controller, that controller can control what the view displays (as the name suggests).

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
    }`/

This is a pretty simple, standard Java class, and it's one part of the Model of this app. It represents a color (again, as the name implies--sensible naming skills are very useful in programming), and is used by `ColorCalculator` to do the main function of this app: "add" colors.

### ColorCalculator