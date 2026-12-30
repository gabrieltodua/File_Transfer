# App 06: To-Do List
**საქმეების სია**  ·  სირთულე: ⭐⭐

> დონეები, რაც გჭირდება: **9, 10, 12, 13, 24, 26, 53**. სხვა არაფერი არ გჭირდება.

## მოკლედ

პატარა აპი, სადაც საქმეებს ამატებ სიაში, ათვალიერებ და შლი. აპი მუშაობს მანამ, სანამ არ აირჩევ `4. Quit`-ს.

## Preview (როგორ უნდა გამოიყურებოდეს აპი)

ეს არის ნამდვილი გაშვება. ის, რაც შენ შეგყავს (`input`), ამ ნიმუშში ისევე ჩანს, როგორც ტერმინალში.

**გაშვება 1:**

```text
1. Add task
2. Show tasks
3. Remove task
4. Quit
Choose: 1
Task: milk
Added: milk
1. Add task
2. Show tasks
3. Remove task
4. Quit
Choose: 1
Task: homework
Added: homework
1. Add task
2. Show tasks
3. Remove task
4. Quit
Choose: 2
1. milk
2. homework
1. Add task
2. Show tasks
3. Remove task
4. Quit
Choose: 3
Number: 1
Removed: milk
1. Add task
2. Show tasks
3. Remove task
4. Quit
Choose: 2
1. homework
1. Add task
2. Show tasks
3. Remove task
4. Quit
Choose: 4
Bye!
```

## რა უნდა შეძლოს აპმა

1. შექმენი ცარიელი სია `tasks = []`.
2. ციკლში ყოველ ჯერზე დაბეჭდე მენიუ (4 ხაზი): `1. Add task`, `2. Show tasks`, `3. Remove task`, `4. Quit`, შემდეგ ჰკითხე `Choose: `.
3. **1** — იკითხე `Task: `, დაამატე სიაში (`append`) და დაბეჭდე `Added: <საქმე>`
4. **2** — თუ სია ცარიელია: `No tasks yet.` თუ არა — დაბეჭდე ყველა საქმე ნომრით: `1. buy milk`, `2. homework` ...
5. **3** — იკითხე `Number: `. თუ ნომერი 1-ზე ნაკლებია ან საქმეების რაოდენობაზე მეტი: `Invalid number.` თუ ტექსტი ჩაწერა რიცხვის ნაცვლად (`try / except ValueError`): `Invalid number.` სხვა შემთხვევაში წაშალე (`pop`) და დაბეჭდე `Removed: <საქმე>`
6. **4** — დაბეჭდე `Bye!` და გამოდი ციკლიდან (`break`).
7. სხვა რამის შემთხვევაში: `Wrong choice.`

## ძალიან მნიშვნელოვანი წესები

- `print`-ის ტექსტები უნდა იყოს **ზუსტად** ისეთი, როგორიც ზემოთაა (ინგლისური, იგივე ასოები, იგივე წერტილები).
- `input("...")`-ის ტექსტი შეგიძლია შენ აირჩიო, მას `check.py` არ ამოწმებს.
- გამოიყენე მხოლოდ ის, რაც ისწავლეთ. `import`, `class`, `lambda`, ერთსტრიქონიანი სიები (list comprehension) და სხვა უცნობი ნივთები `check.py`-ს არ მოეწონება.

## ნაბიჯები (რჩევები)

1. სია და `while True:`
2. მენიუს 4 `print`
3. `if choice == "1"` ... `elif` ... `else`
4. ნომერი: სიის ინდექსი არის `number - 1`.
5. ნომრიანი სია: `number = 1`, ციკლში `number += 1`.

## გაშვება და შემოწმება

```bash
python app.py          # შენი აპის გასაშვებად (ამ საქაღალდეში)
python ../../check.py 6   # შემოწმება
```

ან პროექტის მთავარი საქაღალდიდან: `python check.py 6`
