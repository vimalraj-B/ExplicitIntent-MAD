# Ex.No:2B To create a two screens , first screen will take one number input from user. After click on Factorial button, second screen will open and it should display factorial of the same number using Explicit Intents.
### Developed By : VIMALRAJ B
### Register Number : 212224230304

### AIM:

To create a two screens , first screen will take one number input from user. After click on Factorial button, second screen will open and it should display factorial of the same number using Explicit Intents.


### EQUIPMENTS REQUIRED:

Latest Version Android Studio

### ALGORITHM:

1. Start the application.

2. Create the first Activity with an EditText to enter a number.

3. Create a Button to calculate the factorial.

4. Initialize the EditText and Button using findViewById().

5. Set an OnClickListener() for the Button.

6. Get the number entered by the user.

7. Create an Explicit Intent to navigate from MainActivity to SecondActivity.

8. Pass the entered number using putExtra().

9. Start the SecondActivity using startActivity().

10. Retrieve the number in SecondActivity using getIntent().getIntExtra().

11. Calculate the factorial of the given number.

12. Display the factorial result using TextView.

13. Stop

### PROGRAM:

### MainActivity.java
```python
package com.example.exp_02b;

import android.os.Bundle;
import android.content.Intent;
import android.widget.Button;
import android.widget.EditText;
import androidx.appcompat.app.AppCompatActivity;


public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        EditText editText = findViewById(R.id.editText);
        Button btn = findViewById(R.id.btn);

        btn.setOnClickListener(v -> {

            int n = Integer.parseInt(editText.getText().toString());

            Intent intent = new Intent(MainActivity.this, MainActivity2.class);

            intent.putExtra("number", n);

            startActivity(intent);
        });
    }
}
```
## MainActivity2.java
```python
package com.example.exp_02b;

import android.os.Bundle;
import androidx.appcompat.app.AppCompatActivity;
import android.content.Intent;
import android.widget.Button;
import android.widget.TextView;

public class MainActivity2 extends AppCompatActivity {
    TextView tvResult;
    Button btnBack;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main2);
        tvResult = findViewById(R.id.tvResult);
        btnBack = findViewById(R.id.btnBack);

        int n = getIntent().getIntExtra("number", 0);
        long fact = 1;
        for (int i = 1; i <= n; i++) {
            fact = fact * i;
        }
        tvResult.setText("Factorial of " + n + " = " + fact);
        btnBack.setOnClickListener(v -> {
            Intent intent = new Intent(
                    MainActivity2.this,
                    MainActivity.class
            );
            startActivity(intent);
            finish();
        });
    }
}
```
## activity_main.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <EditText
        android:id="@+id/editText"
        android:layout_width="273dp"
        android:layout_height="72dp"
        android:layout_marginTop="268dp"
        android:hint="Enter a number"
        android:inputType="number"
        android:textSize="24sp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <Button
        android:id="@+id/btn"
        android:layout_width="242dp"
        android:layout_height="55dp"
        android:text="Calculate Factorial"
        android:textSize="20sp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.497"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/editText"
        app:layout_constraintVertical_bias="0.276" />

</androidx.constraintlayout.widget.ConstraintLayout>
```
## activity_main2.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity2">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="FACTORIAL RESULT"
        android:textColor="#263477"
        android:textSize="25sp"
        android:textStyle="bold"
        app:layout_constraintBottom_toTopOf="@+id/tvResult"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.497"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintVertical_bias="0.56" />

    <TextView
        android:id="@+id/tvResult"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginBottom="308dp"
        android:text="Result"
        android:textColor="#16834A"
        android:textSize="23sp"
        android:textStyle="bold"
        app:layout_constraintBottom_toTopOf="@+id/btnBack"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent" />

    <Button
        android:id="@+id/btnBack"
        android:layout_width="297dp"
        android:layout_height="50dp"
        android:layout_marginBottom="140dp"
        android:backgroundTint="#5146E5"
        android:text="Back to First Activity"
        android:textSize="20sp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```
## OUTPUT
<img width="1365" height="741" alt="Screenshot 2026-11-01 224404" src="https://github.com/user-attachments/assets/6c958059-8e16-4eea-a489-3d15dd304e92" />

<img width="1330" height="728" alt="Screenshot 2026-11-01 224437" src="https://github.com/user-attachments/assets/30964086-5800-4d24-b382-7fc2ddd2a092" />

<img width="322" height="623" alt="Screenshot 2026-11-01 224727" src="https://github.com/user-attachments/assets/f8f15a53-83e3-4fd7-a22b-128c6fe68297" />

<img width="336" height="622" alt="Screenshot 2026-11-01 224750" src="https://github.com/user-attachments/assets/992a6fa8-1f68-4278-9148-30f514de2d7e" />


## RESULT
Thus a Simple Android Application create a Explicit Intents using Android Studio is developed and executed successfully.


