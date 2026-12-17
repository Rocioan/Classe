 **1. Oráculo de la suerte (Lotería rápida)**
    - Pide al usuario un número entre **1** y **10** (validado con ```int.TryParse``` y ```while```). Genera **5** números aleatorios del **1** al **10** usando un ```for```, muéstralos y di cuántas veces coincidió con su número (```if```).

<details>
  <summary>Ver solución</summary>

  ```
    Random rnd = new Random();
        int elegido;
        int coincidencias = 0;

        Console.Write("Elige tu número de la suerte (1 - 10): ");
        while (!int.TryParse(Console.ReadLine(), out elegido) || elegido < 1 || elegido > 10)
        {
            Console.Write("Inválido. Introduce un entero entre 1 y 10: ");
        }

        Console.Write("Números sorteados: ");
        for (int i = 0; i < 5; i++)
        {
            int sorteo = rnd.Next(1, 11);
            Console.Write(sorteo + " ");

            if (sorteo == elegido)
            {
                coincidencias++;
            }
        }

        Console.WriteLine($"Tu número ({elegido}) salió {coincidencias} vez/veces.");
  ```

</details>

___

 **2. Adivina si es par o impar**
    - Pide rondas para jugar (**1** a **10** ,validado con ```int.TryParse```).En cada ronda, genera un número aleatorio del **1** al **100**, pide al usuario elegir **1**(Par) o **2**(Impar) con ```TryParse``` y usa ```% 2``` con ```if``` para sumar aciertos. 

<details>
  <summary>Ver solución</summary>

  ```
    Random rnd = new Random();
        int rondas;
        int aciertos = 0;

        Console.Write("¿Cuántas rondas quieres jugar (1 - 10)? ");
        while (!int.TryParse(Console.ReadLine(), out rondas) || rondas < 1 || rondas > 10)
        {
            Console.Write("Inválido. Introduce un entero entre 1 y 10: ");
        }

        for (int i = 1; i <= rondas; i++)
        {
            int numero = rnd.Next(1, 101);
            int eleccion;

            Console.Write($"\nRonda {i}/{rondas} - ¿El número secreto será 1. Par o 2. Impar? ");
            while (!int.TryParse(Console.ReadLine(), out eleccion) || (eleccion != 1 && eleccion != 2))
            {
                Console.Write("Elige 1 (Par) o 2 (Impar): ");
            }

            bool esPar = numero % 2 == 0;
            bool acierto = (eleccion == 1 && esPar) || (eleccion == 2 && !esPar);

            if (acierto)
            {
                Console.WriteLine($"¡Acertaste! Era {numero}.");
                aciertos++;
            }
            else
            {
                Console.WriteLine($"Fallaste. Era {numero}.");
            }
        }

        Console.WriteLine($"Aciertos totales: {aciertos}/{rondas}.");
  ```

</details>

___

 **3. Piedra, papel o tijera al mejor de 3**
    - Usa un ```while``` para jugar rondas hasta que el usuario o la máquina lleguen a **2** victorias (los empates no suman). Valida la jugada (**1**, **2**, **3**) con ```TryParse```, genera la de la máquina con ```rnd.Next(1,4)``` y resuelve el ganador com ```if``` o ```switch```

<details>
  <summary>Ver solución</summary>

  ```
    Random rnd = new Random();
        int vicJugador = 0;
        int vicMaquina = 0;

        while (vicJugador < 2 && vicMaquina < 2)
        {
            int jugador;
            Console.Write("\nElige (1. Piedra, 2. Papel, 3. Tijera): ");
            while (!int.TryParse(Console.ReadLine(), out jugador) || jugador < 1 || jugador > 3)
            {
                Console.Write("Opción inválida. Introduce 1, 2 o 3: ");
            }

            int maquina = rnd.Next(1, 4);
            string nombreMaquina = maquina == 1 ? "Piedra" : (maquina == 2 ? "Papel" : "Tijera");
            Console.WriteLine($"La máquina eligió: {nombreMaquina}");

            if (jugador == maquina)
            {
                Console.WriteLine("Empate. No suma puntos.");
            }
            else if ((jugador == 1 && maquina == 3) ||
                     (jugador == 2 && maquina == 1) ||
                     (jugador == 3 && maquina == 2))
            {
                Console.WriteLine("¡Ganas esta ronda!");
                vicJugador++;
            }
            else
            {
                Console.WriteLine("Gana la máquina esta ronda.");
                vicMaquina++;
            }

            Console.WriteLine($"Marcador: Tú {vicJugador} - {vicMaquina} Máquina");
        }

        Console.WriteLine(vicJugador == 2 ? "\n¡Ganaste la partida!" : "\nPerdiste la partida.");
    
  ```

</details>

___
