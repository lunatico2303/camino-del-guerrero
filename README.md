using System;

class Guerrero
{
    public string Nombre { get; set; }
    public int Fuerza { get; set; }
    public int Resistencia { get; set; }
    public int Energia { get; set; }
    public int Experiencia { get; set; }
    public int Nivel { get; set; }

    public Guerrero(string nombre)
    {
        Nombre = nombre;
        Fuerza = 10;
        Resistencia = 10;
        Energia = 100;
        Experiencia = 0;
        Nivel = 1;
    }

    public void VerEstado()
    {
        Console.WriteLine("\n===== ESTADO DEL GUERRERO =====");
        Console.WriteLine("Nombre: " + Nombre);
        Console.WriteLine("Nivel: " + Nivel);
        Console.WriteLine("Fuerza: " + Fuerza);
        Console.WriteLine("Resistencia: " + Resistencia);
        Console.WriteLine("Energia: " + Energia);
        Console.WriteLine("Experiencia: " + Experiencia);
        Console.WriteLine("================================\n");
    }

    public void EntrenarFuerza(int horas)
    {
        int costo = horas * 10;
        if (horas > 6)
        {
            Console.WriteLine("No puedes entrenar mas de 6 horas.");
            return;
        }
        if (Energia >= costo)
        {
            Fuerza += horas * 2;
            Energia -= costo;
            Experiencia += horas * 5;
            Console.WriteLine("Entrenaste fuerza por " + horas + " horas.");
            SubirNivel();
        }
        else
        {
            Console.WriteLine("Energia insuficiente.");
        }
    }

    public void EntrenarResistencia(int horas)
    {
        int costo = horas * 8;
        if (horas > 6)
        {
            Console.WriteLine("No puedes entrenar mas de 6 horas.");
            return;
        }
        if (Energia >= costo)
        {
            Resistencia += horas * 2;
            Energia -= costo;
            Experiencia += horas * 4;
            Console.WriteLine("Entrenaste resistencia por " + horas + " horas.");
            SubirNivel();
        }
        else
        {
            Console.WriteLine("Energia insuficiente.");
        }
    }

    public void Pelear()
    {
        if (Energia < 20)
        {
            Console.WriteLine("Energia insuficiente para pelear.");
            return;
        }

        Random rnd = new Random();
        int dificultad = rnd.Next(5, 20);
        int poder = Fuerza + Resistencia + (Energia / 10);

        Energia -= 20;

        Console.WriteLine("Comienza la pelea...");
        if (poder > dificultad)
        {
            Console.WriteLine("Ganaste la pelea.");
            Experiencia += 15;
            SubirNivel();
        }
        else
        {
            Console.WriteLine("Perdiste la pelea.");
            Energia -= 10;
            if (Energia < 0) Energia = 0;
        }
    }

    public void Descansar(int horas)
    {
        if (horas > 6)
        {
            Console.WriteLine("No puedes descansar mas de 6 horas.");
            return;
        }

        int recuperacion = horas * 15;
        Energia += recuperacion;
        if (Energia > 100) Energia = 100;
        Console.WriteLine("Descansaste " + horas + " horas y recuperaste energia.");
    }

    private void SubirNivel()
    {
        if (Experiencia >= Nivel * 50)
        {
            Nivel++;
            Experiencia = 0;
            Fuerza += 5;
            Resistencia += 5;
            Energia = 100;
            Console.WriteLine("Subiste al nivel " + Nivel + ".");
        }
    }
}

class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("Simulador de entrenamiento de guerreros");
        Console.Write("Ingresa el nombre de tu guerrero: ");
        string nombre = Console.ReadLine();

        Guerrero jugador = new Guerrero(nombre);
        int opcion = 0;

        do
        {
            Console.WriteLine("\n--- MENU ---");
            Console.WriteLine("1. Ver estado");
            Console.WriteLine("2. Entrenar fuerza");
            Console.WriteLine("3. Entrenar resistencia");
            Console.WriteLine("4. Pelear");
            Console.WriteLine("5. Descansar");
            Console.WriteLine("6. Salir");
            Console.Write("Opcion: ");

            string entrada = Console.ReadLine();
            if (!int.TryParse(entrada, out opcion))
            {
                Console.WriteLine("Entrada no valida.");
                continue;
            }

            switch (opcion)
            {
                case 1:
                    jugador.VerEstado();
                    break;
                case 2:
                    Console.Write("Horas de entrenamiento (max 6): ");
                    if (int.TryParse(Console.ReadLine(), out int horasF))
                        jugador.EntrenarFuerza(horasF);
                    else
                        Console.WriteLine("Entrada no valida.");
                    break;
                case 3:
                    Console.Write("Horas de entrenamiento (max 6): ");
                    if (int.TryParse(Console.ReadLine(), out int horasR))
                        jugador.EntrenarResistencia(horasR);
                    else
                        Console.WriteLine("Entrada no valida.");
                    break;
                case 4:
                    jugador.Pelear();
                    break;
                case 5:
                    Console.Write("Horas de descanso (max 6): ");
                    if (int.TryParse(Console.ReadLine(), out int horasD))
                        jugador.Descansar(horasD);
                    else
                        Console.WriteLine("Entrada no valida.");
                    break;
                case 6:
                    Console.WriteLine("Juego terminado.");
                    break;
                default:
                    Console.WriteLine("Opcion no valida.");
                    break;
            }

        } while (opcion != 6);
    }
}
