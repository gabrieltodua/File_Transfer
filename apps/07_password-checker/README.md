# App 07: Password Checker
**პაროლის შემმოწმებელი**  ·  სირთულე: ⭐⭐

> დონეები, რაც გჭირდება: **8, 9, 10, 14, 20**. სხვა არაფერი არ გჭირდება.

## მოკლედ

აპი ამოწმებს პაროლს 4 წესით და ანიჭებს ქულას.

## Preview (როგორ უნდა გამოიყურებოდეს აპი)

ეს არის ნამდვილი გაშვება. ის, რაც შენ შეგყავს (`input`), ამ ნიმუშში ისევე ჩანს, როგორც ტერმინალში.

**გაშვება 1:**

```text
Password: Python2026
[OK] At least 8 characters
[OK] Has a digit
[OK] Has a big letter
[OK] Has a small letter
Score: 4/4
Strong password!
```

**გაშვება 2:**

```text
Password: abc
[X] At least 8 characters
[X] Has a digit
[X] Has a big letter
[OK] Has a small letter
Score: 1/4
Weak password.
```

## რა უნდა შეძლოს აპმა

1. იკითხე პაროლი `Password: `
2. დაბეჭდე 4 ხაზი ამ რიგით. თუ წესი სრულდება — `[OK] ...`, თუ არა — `[X] ...`:
   - `At least 8 characters` (`len()`)
   - `Has a digit` (ციფრი 0-9)
   - `Has a big letter` (დიდი ასო A-Z)
   - `Has a small letter` (პატარა ასო a-z)
3. ციფრის და ასოების საპოვნელად გამოიყენე `for` ციკლი და `in` სტრიქონზე, მაგ.: `ch in "0123456789"`
4. დაბეჭდე ქულა: `Score: <ქულა>/4` (ყოველი შესრულებული წესი 1 ქულაა)
5. 4 ქულა — `Strong password!` · 3 ქულა — `Medium password.` · დანარჩენი — `Weak password.`

## ძალიან მნიშვნელოვანი წესები

- `print`-ის ტექსტები უნდა იყოს **ზუსტად** ისეთი, როგორიც ზემოთაა (ინგლისური, იგივე ასოები, იგივე წერტილები).
- `input("...")`-ის ტექსტი შეგიძლია შენ აირჩიო, მას `check.py` არ ამოწმებს.
- გამოიყენე მხოლოდ ის, რაც ისწავლეთ. `import`, `class`, `lambda`, ერთსტრიქონიანი სიები (list comprehension) და სხვა უცნობი ნივთები `check.py`-ს არ მოეწონება.

## ნაბიჯები (რჩევები)

1. სამი ცვლადი True/False-ით: `has_digit`, `has_big`, `has_small`, თავიდან `False`.
2. ციკლი `for ch in password:`
3. მერე 4 `if/else` და `score += 1`.

## გაშვება და შემოწმება

```bash
python app.py          # შენი აპის გასაშვებად (ამ საქაღალდეში)
python ../../check.py 7   # შემოწმება
```

ან პროექტის მთავარი საქაღალდიდან: `python check.py 7`
