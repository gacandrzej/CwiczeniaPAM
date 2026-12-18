# Ćwiczenia 9 -- Android studio -- Paint, Canvas

Na koniec zajęć prześlij pliki źródłowe (.xml, .java)+ obrazek do zasobu
w teams.

1. Utwórz nowy projekt o nazwie MyDraw na podstawie Empty Views Activity
    (dobrać odpowiednie API ).
2. Otworzyć dokumentację:
    <https://developer.android.com/training/custom-views/create-view>

    <https://developer.android.com/training/custom-views/custom-drawing>

3. Utwórz klasę MyTestView i rozszerzyć o klasę View (extends) na
    kształt:
    ![image1](media/image1.png)
4. Dodaj konstruktor z dwoma parametrami (Context context, AttributeSet
    attrs)
5. Zaimplementuj metody:

   ```java
    @Override protected void onDraw(Canvas canvas)
    @Override protected void onMeasure(int widthMeasureSpec, int heightMeasureSpec)
    private void init()  - wywołaj w konstruktorze lub w onDraw()
   ```

6. Dodaj do activity_main.xml swój widok:

    ![image2](media/image2.png)

    ![image3](media/image3.png)

7. Narysuj koło z użyciem:

   ```java
   redPaint.setColor(Color.rgb(255,0,0)) 
   drawCircle(x,y,promien,redPaint) 
   ```

8. Wykonaj testy na metodach:

   ![image4](media/image4.png)

   ![luk](../../media/2026-12-18-08-18-53.png)

   ![gradientLiniowy](../../media/2026-12-18-08-20-05.png)

9. Przetestuj działanie.

10. Zdefiniuj własne atrybuty w **res/values/attrs.xml**

   ![image5](media/image5.png)

1. Dodaj wybrane fonty dla czcionki, a następnie przetestuj napisy po
   ścieżce, po kole.

2. Narysuj pieciokąt wykorzystując rysowanie „po ścieżce".

3. Stwórz klasę rysującą wykres funkcji sinus, cosinus, tangens i cotangens z układem, podziałką i
    skalą.
    Wskazówki: użyj metod:

   ```java
   drawPoint
   setStrokeWidth(5)
   ```

4. Stwórz klasę rysującą wykres funkcji tangens z układem, podziałką i
    skalą.

5. Dodaj obsługę gestów: skalowanie i przesunięcie:

    [*https://developer.android.com/training/gestures/scale#scale*](https://developer.android.com/training/gestures/scale#scale)

6. Wykonaj również:
    - zaprojektuj rysowanie gwiazdy na podstawie danych punktów

   ![gwiazda](../../media/2026-12-18-08-16-52.png)

    - zaprojektuj rysowanie trapezu
    - dodaj obsługę rysowania przez dotyk
7. KONIEC.
