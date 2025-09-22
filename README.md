Specialisterne Academy
Uge 1 Opgave 2 - ToDo Liste

Af John Høeg

## Om projektet

Dette projekt er en tekstbaseret ToDo-liste applikation skrevet i C#. Programmet giver brugeren mulighed for at administrere opgaver via en simpel menubaseret grænseflade.

### Funktioner

- Tilføj opgaver til listen
- Fjern opgaver ved at angive opgavens nummer
- Se alle opgaver
- Markér opgaver som fuldført
- Afslut programmet

Opgaverne gemmes i en dynamisk liste (`List<string>`), og programmet kører i en loop, indtil brugeren vælger at afslutte.

### Kanban Board Udvidelse

Programmet kan udvides til at understøtte et Kanban board med tre faser:
- **To Do**: Opgaver der skal udføres
- **In Progress**: Opgaver der er i gang
- **Done**: Opgaver der er fuldført

Brugeren kan flytte opgaver mellem faserne og se opgaver opdelt efter deres aktuelle status.

### Avanceret Udvidelse

Der kan tilføjes funktionalitet for:
- Prioritet (Lav, Mellem, Høj)
- Deadline (dato og tid)
- Sortering af opgaver efter prioritet og deadline
- Advarsel om forfaldne opgaver

Dette kræver en udvidet opgaveklasse, der indeholder beskrivelse, status, prioritet og deadline.

### Teknisk

- Opgaver lagres i en `List<Task>` klasse
- Brugerinput håndteres med `Console.ReadLine()`
- Programmet benytter en `while`-loop til menuhåndtering
- Deadlines håndteres med `DateTime` klassen
- Opgaver kan sorteres ved at implementere `IComparable<Task>`

### Kom i gang

1. Klon projektet
2. Åbn i Visual Studio eller tilsvarende IDE
3. Kør programmet og følg menuen i konsollen

### Eksempel på opgaveklasse

```csharp
public class Task : IComparable<Task>
{
    public string Description { get; set; }
    public StatusType Status { get; set; }
    public PriorityType Priority { get; set; }
    public DateTime Deadline { get; set; }

    public int CompareTo(Task other)
    {
        int priorityCompare = Priority.CompareTo(other.Priority);
        if (priorityCompare != 0) return priorityCompare;
        return Deadline.CompareTo(other.Deadline);
    }
}
```

### Status og Prioritet Enum

```csharp
public enum StatusType { ToDo, InProgress, Done }
public enum PriorityType { Lav, Mellem, Høj }
```

### Licens

MIT