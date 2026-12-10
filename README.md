# ANDROID STUDIO – ADDITION OF TWO NUMBERS

**Student Name:** GOKULRAJ K  
**Register Number:** 212225040096

**Application Name:** Addition   
**Platform:** Android Studio  Code
**Programming Language:** Java

## 1. AIM

To create an Android application to get two numbers from the user and display their addition result on the next page using Android Studio.

## 2. PROCEDURE

1. Open Android Studio and create a new project.
2. Select Empty Views Activity.
3. Design the first page using two EditText fields and a Calculate button.
4. Create another XML layout named `activity2.xml`.
5. Create a Java class named `ResultActivity`.
6. Get the two input values using EditText.
7. Add the two numbers when the Calculate button is clicked.
8. Pass the result using Intent.
9. Display the answer on the second page using TextView.
10. Run the application in the Android Emulator.

## 3. PROGRAM CODE

### activity_main.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="25dp"
    android:background="#F5F5F5">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/addition_calculator"
        android:textSize="26sp"
        android:textStyle="bold"
        android:textColor="#333333"
        android:layout_marginBottom="35dp"/>

    <EditText
        android:id="@+id/num1"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="@string/enter_first_number"
        android:inputType="numberDecimal|numberSigned"
        android:importantForAutofill="no"/>

    <EditText
        android:id="@+id/num2"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="@string/enter_second_number"
        android:inputType="numberDecimal|numberSigned"
        android:layout_marginTop="15dp"
        android:importantForAutofill="no"/>

    <Button
        android:id="@+id/add"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="@string/add"
        android:layout_marginTop="25dp"/>

    <TextView
        android:id="@+id/result"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="@string/result"
        android:textSize="22sp"
        android:textStyle="bold"
        android:textColor="#222222"
        android:gravity="center"
        android:layout_marginTop="30dp"/>

</LinearLayout>
```

### C. MainActivity.java

```java
package com.example.workshop;

import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    EditText num1, num2;
    Button add;
    TextView result;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        num1 = findViewById(R.id.num1);
        num2 = findViewById(R.id.num2);
        add = findViewById(R.id.add);
        result = findViewById(R.id.result);

        add.setOnClickListener(v -> {
            if (num1.getText().toString().isEmpty() ||
                    num2.getText().toString().isEmpty()) {
                result.setText(getString(R.string.error_message));
                return;
            }

            int a = Integer.parseInt(num1.getText().toString());
            int b = Integer.parseInt(num2.getText().toString());

            int sum = a + b;

            result.setText(getString(R.string.result_text,sum));
        });
    }
}
```


## 4. SAMPLE INPUT

- First Number: 54
- Second Number: 87

## 5. OUTPUT

**Expected Output:**
<img width="1920" height="1080" alt="Screenshot (215)" src="https://github.com/user-attachments/assets/bf7a58ef-eb2c-407e-b2b8-fdea0d7a449c" />

<img width="1920" height="1080" alt="Screenshot (213)" src="https://github.com/user-attachments/assets/199463de-97b7-4b3a-8b8c-c2b2be296e58" />

<img width="1920" height="1080" alt="Screenshot (214)" src="https://github.com/user-attachments/assets/37d8a308-3e9f-4e6d-860a-5cb53c79af7b" />


Answer: 141

The application displays the calculated result on the third page.

## 6. RESULT

Thus, the Android application for adding two numbers was successfully created using Java and Android Studio. The result is displayed on the next activity using Intent.
