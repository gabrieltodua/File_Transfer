# App 10: Quiz Game
**ვიქტორინა**  ·  სირთულე: ⭐⭐⭐

> დონეები, რაც გჭირდება: **24, 30, 36, 45, 47**. სხვა არაფერი არ გჭირდება.

## მოკლედ

3 კითხვა, ქულები და ბოლოს კომენტარი. კითხვები ინახება სიაში, სადაც თითო კითხვა tuple-ია `(კითხვა, პასუხი)`.

## Preview (როგორ უნდა გამოიყურებოდეს აპი)

ეს არის ნამდვილი გაშვება. ის, რაც შენ შეგყავს (`input`), ამ ნიმუშში ისევე ჩანს, როგორც ტერმინალში.

**გაშვება 1:**

```text
Question 1: What is 2 + 2?
Answer: 4
Correct!
Question 2: What is the capital of Georgia?
Answer: Tbilisi
Correct!
Question 3: How many days are in a week?
Answer: 7
Correct!
Score: 3/3
Excellent!
```

**გაშვება 2:**

```text
Question 1: What is 2 + 2?
Answer:  4 
Correct!
Question 2: What is the capital of Georgia?
Answer: TBILISI
Correct!
Question 3: How many days are in a week?
Answer: 6
Wrong! The answer is 7.
Score: 2/3
Good job!
```

## რა უნდა შეძლოს აპმა

1. სია `questions` ზუსტად ამ 3 tuple-ით:
   - `("What is 2 + 2?", "4")`
   - `("What is the capital of Georgia?", "tbilisi")`
   - `("How many days are in a week?", "7")`
2. `for` ციკლით გადაუარე კითხვებს. თითოეულისთვის დაბეჭდე `Question <ნომერი>: <კითხვა>` და იკითხე `Answer: `
3. პასუხს `strip()` და `lower()` გაუკეთე შედარებამდე (ე.ი. ` TBILISI ` სწორია).
4. სწორი პასუხი: `Correct!` (+1 ქულა). არასწორი: `Wrong! The answer is <სწორი პასუხი>.`
5. ბოლოს დაბეჭდე `Score: <ქულა>/3`
6. დაწერე ფუნქცია `get_comment(score)`, რომელიც `return`-ით აბრუნებს: 3 → `Excellent!`, 2 → `Good job!`, სხვა → `Keep practicing!` და დაბეჭდე ის.

## ძალიან მნიშვნელოვანი წესები

- `print`-ის ტექსტები უნდა იყოს **ზუსტად** ისეთი, როგორიც ზემოთაა (ინგლისური, იგივე ასოები, იგივე წერტილები).
- `input("...")`-ის ტექსტი შეგიძლია შენ აირჩიო, მას `check.py` არ ამოწმებს.
- გამოიყენე მხოლოდ ის, რაც ისწავლეთ. `import`, `class`, `lambda`, ერთსტრიქონიანი სიები (list comprehension) და სხვა უცნობი ნივთები `check.py`-ს არ მოეწონება.

## ნაბიჯები (რჩევები)

1. `for question, answer in questions:` — tuple-ის ორივე ნაწილს ერთად იღებ.
2. `number = 1` ციკლამდე, `number += 1` ციკლის ბოლოს.
3. ფუნქცია ფაილის თავში, გამოძახება ბოლოს.

## გაშვება და შემოწმება

```bash
python app.py          # შენი აპის გასაშვებად (ამ საქაღალდეში)
python ../../check.py 10   # შემოწმება
```

ან პროექტის მთავარი საქაღალდიდან: `python check.py 10`
