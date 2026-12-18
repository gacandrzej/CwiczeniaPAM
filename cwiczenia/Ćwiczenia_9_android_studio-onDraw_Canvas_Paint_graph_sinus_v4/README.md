# Ćwiczenia 9 -- Android studio -- Paint, Canvas

Na koniec zajęć prześlij pliki źródłowe (.xml, .java)+ obrazek do zasobu
w teams.

1. Utwórz nowy projekt o nazwie MyDraw na podstawie Empty Views Activity
    (dobrać odpowiednie API ).
1. Otworzyć dokumentację:
    <https://developer.android.com/training/custom-views/create-view>

    <https://developer.android.com/training/custom-views/custom-drawing>

1. Utwórz klasę MyTestView i rozszerzyć o klasę View (extends) na
    kształt:

   ```java
   private Paint bluePaint = null;
    private Paint redPaint = null;
    private Paint greenPaint = null;
    private Paint yellowPaint = null;
    private Paint linearGradientPaint = null;
    private Paint radialGradientPaint = null;
    private Paint textPaint;
    private Paint piePaint;
    private Paint shadowPaint;
    private Path polygonPath;
    private List<Point> points = null;
    private int width;
    private int height;
    private final String TAG = "MyOnDraw";
    private Path path;
    private Bitmap appleBitmap;

   public class MyTestView extends View {
   }
   ```

1. Dodaj konstruktor z dwoma parametrami (Context context, AttributeSet
    attrs)

   ```java
   public MyTestView(Context context, @Nullable AttributeSet attrs) {
        super(context, attrs);
        points = new ArrayList<>();
    }
   ```

1. Zaimplementuj metody:

   ```java
    @Override protected void onDraw(Canvas canvas)
    @Override protected void onMeasure(int widthMeasureSpec, int heightMeasureSpec)
    private void init()  - wywołaj w konstruktorze lub w onDraw()
   ```

1. Metoda onDraw():

   ```java
   @Override
    protected void onDraw(Canvas canvas) {
        super.onDraw(canvas);
        init();
        initDoc();
        initShader();
        myDraw(canvas);
    }
   ```

1. Metoda myDraw(Canvas canvas):

   ```java
     Log.v(TAG,getHeight() + " "+ getWidth());
     canvas.drawCircle(width/2, height/2,100,bluePaint);
     canvas.drawLine(20,30,width-20,30,greenPaint);
     canvas.drawText("Simple application 2023!!!",20,height-50,redPaint);
     canvas.drawTextOnPath("Mistrzostwa Świata w ...", path,0,0,redPaint);
     canvas.drawRect(45,45,width-195,135,redPaint);
     // własne metody
     drawHexagon(canvas);

     drawSinus(canvas);
     // Załaduj bitmapę z zasobów (załóżmy, że apple.png jest w folderze drawable)

     myDrawBitmap(canvas);
   ```

1. Dodaj do activity_main.xml swój widok:

    ```xml
    <?xml version="1.0" encoding="utf-8"?>

   <RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <view class="com.example.mydraw.MyTestView"
        android:layout_width="match_parent"
        android:layout_height="match_parent"/>

   </RelativeLayout>
    ```

1. Metoda init():

   ```java
   private void init(){
        int heightPixels = getResources().getDisplayMetrics().heightPixels;
        int widthPixels = getResources().getDisplayMetrics().widthPixels;
        Log.v(TAG, "init(): heightPixels="+ heightPixels +" widthPixels="+ widthPixels +" ");
        Log.v(TAG, "init(): getWith="+ getWidth() +" getHeight="+ getHeight() +" ");
        Log.d(TAG, "init(): width="+width+" height="+height);

        // blue
        bluePaint = new Paint();
        // zwykły sposób: bluePaint.setColor(Color.BLUE);
        bluePaint.setColor(getResources().getColor(R.color.blue,null));
        bluePaint.setTextSize(125);
        bluePaint.setStrokeWidth(30);
        bluePaint.setTypeface(tf);
        bluePaint.setStyle(Paint.Style.FILL_AND_STROKE);
        // red
        redPaint = new Paint();
        redPaint.setColor(   getResources().getColor( R.color.red, null) );
        redPaint.setTextSize(85);
        redPaint.setTypeface(tf);
   }
   ```

1. Narysuj koło z użyciem:

   ```java
   redPaint.setColor(Color.rgb(255,0,0)) 
   drawCircle(x,y,promien,redPaint) 
   ```

1. Wykonaj testy na metodach:

   ![image4](media/image4.png)

   ![luk](../../media/2026-12-18-08-18-53.png)

   ![gradientLiniowy](../../media/2026-12-18-08-20-05.png)

1. Przetestuj działanie drawBitmap:

   ```java
   private void myDrawBitmap(Canvas canvas) {
        appleBitmap = BitmapFactory.decodeResource(getResources(), R.drawable.apple);

        // Ustaw gęstość na wartość odpowiadającą gęstości ekranu urządzenia
        DisplayMetrics metrics = getResources().getDisplayMetrics();
        canvas.setDensity(metrics.densityDpi);

        canvas.drawBitmap(appleBitmap, 0, 0, null);
    }
   ```

   ![jablko](../../media/2026-12-18-08-52-26.png)

1. Zdefiniuj własne atrybuty w **res/values/attrs.xml**

   ![image5](media/image5.png)

1. Dodaj wybrane fonty dla czcionki, a następnie przetestuj napisy po
   ścieżce, po kole.

   ```java
   Typeface tf =getResources().getFont(R.font.rage);
   // blue
   bluePaint = new Paint();
   bluePaint.setColor(getResources().getColor(R.color.blue,null));
   bluePaint.setTextSize(125);
   bluePaint.setStrokeWidth(30);
   bluePaint.setTypeface(tf);
   bluePaint.setStyle(Paint.Style.FILL_AND_STROKE);
   ```

   ![tekst](../../media/2026-12-18-08-49-09.png)

1. Narysuj pieciokąt wykorzystując rysowanie „po ścieżce".

   ```java

   ```

1. Stwórz klasę rysującą wykres funkcji sinus, cosinus, tangens i cotangens z układem, podziałką i
    skalą.
    Wskazówki: użyj metod:

   ```java
   drawPoint
   setStrokeWidth(5)
   ```

1. Stwórz klasę rysującą wykres funkcji tangens z układem, podziałką i
    skalą.

1. Dodaj obsługę gestów: skalowanie i przesunięcie:

    [*https://developer.android.com/training/gestures/scale#scale*](https://developer.android.com/training/gestures/scale#scale)

1. Wykonaj również:
    - zaprojektuj rysowanie gwiazdy na podstawie danych punktów

   ![gwiazda](../../media/2026-12-18-08-16-52.png)

    - zaprojektuj rysowanie trapezu
    - dodaj obsługę rysowania przez dotyk
1. KONIEC.
