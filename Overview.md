The demo app project has a bunch of files in it, but we only really care about four of them. These are the `CalculateActivity.java`, `Color.java`, `ColorCalculator.java`, and `activity_calculate.xml` files. (The first three can be found at `ExampleApp/src/main/java/com/jpsappclub/exampleapp/`, while the last one can be found at `ExampleApp/app/src/main/res/layout/`.) These four files embody the Model-View-Controller model. How so? Let's take a look at a stripped-down version of them.
## `CalculateActivity.java`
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