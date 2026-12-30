# App 13: ATM
**ბანკომატი**  ·  სირთულე: ⭐⭐⭐⭐⭐

> დონეები, რაც გჭირდება: **45, 47, 49, 53**. სხვა არაფერი არ გჭირდება.

## მოკლედ

საბოლოო პროექტი: ბანკომატი ბალანსით. ფუნქციები ცვლიან გლობალურ ცვლადს `balance`.

## Preview (როგორ უნდა გამოიყურებოდეს აპი)

ეს არის ნამდვილი გაშვება. ის, რაც შენ შეგყავს (`input`), ამ ნიმუშში ისევე ჩანს, როგორც ტერმინალში.

**გაშვება 1:**

```text
1. Check balance
2. Deposit
3. Withdraw
4. Exit
Choose: 2
Amount: 50
Deposited 50. Balance: 150
1. Check balance
2. Deposit
3. Withdraw
4. Exit
Choose: 3
Amount: 30
Withdrew 30. Balance: 120
1. Check balance
2. Deposit
3. Withdraw
4. Exit
Choose: 3
Amount: 500
Not enough money.
1. Check balance
2. Deposit
3. Withdraw
4. Exit
Choose: 1
Balance: 120
1. Check balance
2. Deposit
3. Withdraw
4. Exit
Choose: 4
Bye!
```

## რა უნდა შეძლოს აპმა

1. `balance = 100` ფაილის თავში.
2. დაწერე `deposit(amount)` და `withdraw(amount)`. ორივე იყენებს `global balance`.
3. `deposit` ამატებს და ბეჭდავს `Deposited <თანხა>. Balance: <ბალანსი>`
4. `withdraw`: თუ თანხა ბალანსზე მეტია — `Not enough money.` თუ არა — აკლებს და ბეჭდავს `Withdrew <თანხა>. Balance: <ბალანსი>`
5. მენიუ (4 ხაზი): `1. Check balance`, `2. Deposit`, `3. Withdraw`, `4. Exit`, შემდეგ `Choose: `
6. **1** — `Balance: <ბალანსი>` · **4** — `Bye!` და გასვლა · სხვა: `Wrong choice.`
7. **2** და **3** — იკითხე `Amount: ` (`int`). თუ 0 ან უარყოფითია: `Amount must be positive.` თუ ტექსტია (`ValueError`): `Please enter a number.`

## ძალიან მნიშვნელოვანი წესები

- `print`-ის ტექსტები უნდა იყოს **ზუსტად** ისეთი, როგორიც ზემოთაა (ინგლისური, იგივე ასოები, იგივე წერტილები).
- `input("...")`-ის ტექსტი შეგიძლია შენ აირჩიო, მას `check.py` არ ამოწმებს.
- გამოიყენე მხოლოდ ის, რაც ისწავლეთ. `import`, `class`, `lambda`, ერთსტრიქონიანი სიები (list comprehension) და სხვა უცნობი ნივთები `check.py`-ს არ მოეწონება.

## ნაბიჯები (რჩევები)

1. `global balance` თითო ფუნქციის პირველ ხაზზე.
2. `try / except ValueError` თანხის წაკითხვაზე.
3. ჯერ ფუნქციები, მერე მენიუ.

## გაშვება და შემოწმება

```bash
python app.py          # შენი აპის გასაშვებად (ამ საქაღალდეში)
python ../../check.py 13   # შემოწმება
```

ან პროექტის მთავარი საქაღალდიდან: `python check.py 13`
