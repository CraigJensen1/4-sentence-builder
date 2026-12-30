# Lesson: 4: Sentence Builder

Cheat concern: medium

## Estimated time

~40 minutes

## Goal

Write a C# program that asks the user for three words and joins them into one sentence with a method you write.

## Concepts

Reading input with Console.ReadLine(), string variables in camelCase, joining strings (concatenation), a method in PascalCase with parameters, and comments that explain why.

## Instructions (step by step)

Lesson: Sentence Builder. The student writes a program that asks for a hero class, a weapon and an action, joins the three words into one sentence in a method they write, and displays it.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. Ask for three words. Recap Console.ReadLine from assignment 3. This assignment uses Console.WriteLine for the prompts, so the user types on the line below. Each answer goes into its own string variable with a clear camelCase name. Ask what a variable name should tell the reader.
3. Join words. New idea: concatenation, joining strings with +. Show the pet example. Point out that C# adds no spaces by itself, so spaces and the final period have to be inside the quoted parts. If the student asks, string interpolation with $ is fine too.
4. A method that does the joining. Recap parameters from assignment 3. The student writes one PascalCase method that receives the three words and puts the sentence together. It may print the sentence itself or return it for Main to print: accept both. Show the return example only if the student wants to return it. The sentence is displayed with Console.WriteLine.
5. Comments. A good comment says why something is there. Ask for at least two of the student's own: one about the variables and one about the output. Do not write them for the student.
6. Test it. Have the student run it twice with different words and read the sentence out loud. Check spaces and the period. Words like "elf" give "a elf" when the sentence uses "a": that is fine here, but ask whether they noticed.
7. Explain it. Ask the student, in their own words, how the three words get from the keyboard into the finished sentence, and what the method does.

Common mistakes: no spaces around the joined words, a variable name typed inside the quotes so its name is printed instead of its value, words in the wrong order in the call, joining the sentence in Main and leaving the method empty or never calling it, PascalCase variables or a camelCase method, comments that only repeat the code.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Communication**: Write prompts a stranger would understand, and comments that say what the code is for, not just what it does. (the skill: Exchange ideas clearly and purposefully across oral, written, and digital modes for a given audience.)
- **Critical Thinking**: When the sentence comes out wrong, such as words stuck together, work out from the output which part of the code causes it. (the skill: Analyze information, evaluate competing claims, and apply reasoning to new and unfamiliar problems.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Ask for three words**
   Student must show: The program prompts with Console.WriteLine for a hero class, a weapon and an action, and stores each answer in its own camelCase string variable.
3. **Build the sentence in a method**
   Student must show: A PascalCase method receives the three words as parameters and joins them into one sentence. It either prints the sentence or returns it.
4. **Show the sentence**
   Student must show: Main uses the method after the input. Running it with two different sets of words shows one complete sentence each time, with the words the user typed, correct spaces and a period.
5. **Add your comments**
   Student must show: At least two comments in the student's own words: one explains the purpose of the variables, one explains the output.
6. **Explain it**
   Student must show: The student explains in their own words how the typed words get from the variables into the finished sentence, and what the method does.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 6
Minutes per checkpoint: about 5

- After checkpoint 1: "Checkpoint 1 of 6 done · about 35 minutes left"
- After checkpoint 2: "Checkpoint 2 of 6 done · about 25 minutes left"
- After checkpoint 3: "Checkpoint 3 of 6 done · about 20 minutes left"
- After checkpoint 4: "Checkpoint 4 of 6 done · about 15 minutes left"
- After checkpoint 5: "Checkpoint 5 of 6 done · about 5 minutes left"
- After checkpoint 6: "Checkpoint 6 of 6 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### Asking on one line, reading the next

```csharp
Console.WriteLine("What is your favorite season?");
string favoriteSeason = Console.ReadLine();
Console.WriteLine(favoriteSeason);
```

### Joining strings with + (mind the spaces)

```csharp
string petName = "Biscuit";
string label = "My dog " + petName + " is asleep.";
Console.WriteLine(label);
```

### A method that joins and returns

```csharp
static string FileLabel(string month, int year)
{
    return month + "-" + year;
}
```

### Using what a method returns

```csharp
string label = FileLabel("March", 2027);
Console.WriteLine(label);
Console.WriteLine(FileLabel("April", 2027));
```

### A comment that says why

```csharp
// The store closes early on Sunday, so the hours differ.
int sundayHours = 6;
int weekdayHours = 10;
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
