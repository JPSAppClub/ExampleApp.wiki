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
    }

### activity_calculate
![XML code not shown](https://drive.google.com/file/d/0B9o03x-eEnd1WDEySm9MZF91MGM/view?usp=sharing)

You'll notice that in `CalculateActivity.java`, there is a line that reads: `setContentView(R.id.activity_calculate);`
What this line is doing is hooking up `CalculateActivity`, a controller, to `activity_calculate`, which is a view (the sole view of this app). The code of this file (not shown) defines user interface elements like text, images, and buttons, which are displayed to the user. And when it's hooked up to a controller, that controller can control what the view displays (as the name suggests).

### Color

### ColorCalculator