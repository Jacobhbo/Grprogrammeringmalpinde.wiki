# Velkommen til Gr. Programmering Målpinde!
https://subscription.packtpub.com/book/programming/9781789805864/2/ch02lvl1sec10/basic-data-types
### Målpinde:


1. Eleven kan anvende et programmeringssprog til at udarbejde mindre konsolprogrammer, herunder fejlfinde og teste dem.

Det her er et simpelt konsolprogram hvor man skriver sit navn og derfeter udskriver en personlig hilsen
```
using System;

class Program
{
    static void Main(string[] args)
    {
       Console.WriteLine("Hej Verden!");
       Console.Write("Indtast dit navn: );
       string navn = Console.ReadLine();
       Console.WriteLine($"Velkommen, {navn}!");
       Console.ReadKey();
    }
}

```

**2. Eleven kan vælge en hensigtsmæssig datatype til en opgave.**                                                                                      

1. The integral types. C# understøtter otte heltalstyper, der repræsenterer forskellige intervaller af integrale tal.
2. The floating-points types. The floating-point types are used to represent numbers having fractional components.
3. The decimal type. The decimal type can represent up to 28 decimal places.
4. The char type. The character type is used to represent a 16-bit Unicode character.
5. The bool type. C# uses the bool keyword to represent the Boolean type.
<img src="https://user-images.githubusercontent.com/111510486/234839947-992c4d6f-ec97-45f5-8d21-b11f337e7bda.png" width="500" height="300">
<img src="https://user-images.githubusercontent.com/111510486/234840734-1539c34d-deae-4618-8272-49c1b7e6ebdd.png" width="400" height="300">
<img src="https://user-images.githubusercontent.com/111510486/234842665-654e6794-7f12-4004-9a86-73b0b00f6f11.png" width="325" height="150">
<img src="https://user-images.githubusercontent.com/111510486/234842943-03749f56-2f4c-4350-9899-3e6f9917bbd7.png" width="325" height="150">
<img src="https://user-images.githubusercontent.com/111510486/234851469-94403e7a-6656-4d23-949e-749be35072c0.png" width="325" height="150">
<img src="https://user-images.githubusercontent.com/111510486/234851933-44978fc1-8e42-4211-9498-3b6a85a59af4.png" width="325" height="150">




3. Eleven kan oprette og gøre brug af både enkelt- og multidimensionelle arrays.

```
// Erklærer enkeltdimensionelt array
string[] Books = new string[5];
Books[0] = "C#";
Books[1] = "Java";
Books[2] = "VB.NET";
Books[3] = "C++";
Books[4] = "C";

fx Console.WriteLine([Books[1]);
```

```
int[,] arr2d = new int[3,2]{  
                              {1, 2},
                              {3, 4},
                              {5, 6}
                           };
arr2d[0, 0]; // retunere 1
arr2d[2, 1]; // retunere 6
```



4. Eleven kan erklære og anvende simple metoder.

```
static void Chorizo()
{
  Console.WriteLine("Chorizo er bussin");
}

static void Main(string[] args)
{
Chorizo();
}
```

5. Eleven kan diagrammere sit arbejde.

USE CASE diagram:

<img src="https://user-images.githubusercontent.com/111510486/235779078-4cbf4367-f90e-409a-9033-368bede2dcd4.png" width="600" height="450">



6. Eleven kan benytte forskellige kontrolstrukturer.

**Betingelse:**

**IF statement:**
```
int x = 10;
if (x > 5) {
    Console.WriteLine("x er større end 5");
} else {
    Console.WriteLine("x er mindre end eller lig med 5");
}
```

**Do-While:**

```
int count = 0;
do
{
    Console.WriteLine("Count er: " + count);
    count++;
}
while (count < 5);
```


7. Eleven kan erklære og bruge variable samt konstanter.

```
int a = 5;
int b = 7;
int sum = a + b;
Console.WriteLine("Summen af {0} og {1} er {2}", a, b, sum);
```



konstant en værdi, der ikke kan ændres under kørslen af programmet.

```
const double pi = 3.141592653589793;
double radius = 5;
double area = pi * radius * radius;
Console.WriteLine("Arealet af en cirkel med radius {0} er {1}", radius, area);
```

8. Eleven kan redegøre for brugen af kodekommentar.

```
// Denne metode tager to tal som input og returnerer deres sum.
public int AddNumbers(int a, int b)
{
   int sum = a + b;
   return sum;
```


9. Eleven kan versionsstyre sit arbejde.
oprette et Git repository, som er en samling af filer og mapper, der indeholder ens projekt.

git init: Initialiserer et nyt Git repository i den aktuelle mappe.

git add .: Tilføjer alle ændringer i den aktuelle mappe til staging area.

git commit -m "Commit besked": Commite de ændringer, der er tilføjet til staging 

10. Eleven kan benytte et debugging-værktøj.

![image](https://user-images.githubusercontent.com/111510486/235783956-b581baac-c7da-4040-9269-ea7b041cb673.png)


11. Eleven kan vælge hensigtsmæssige datatyper til variable og metoder.

**En char-datatype er mere effektiv til at gemme en enkelt karakter og tager mindre hukommelsesplads end en string-datatype.**

![image](https://user-images.githubusercontent.com/111510486/235784793-f951c72d-e764-4208-ab1f-64cf17fdd6f2.png)


12. Eleven kan erklære og oprette metoder i et objekt med og uden returværdi og parametre, samt gøre brug af disse.

![image](https://user-images.githubusercontent.com/111510486/235785473-bf00f8c0-bfbb-455e-9b93-b26edbc7b96f.png)

