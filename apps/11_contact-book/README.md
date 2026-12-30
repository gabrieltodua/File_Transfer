# App 11: Contact Book
**საკონტაქტო წიგნი**  ·  სირთულე: ⭐⭐⭐⭐

> დონეები, რაც გჭირდება: **38, 41, 43, 47**. სხვა არაფერი არ გჭირდება.

## მოკლედ

ტელეფონის წიგნი: dictionary-ში dictionary. თითო მეგობარს აქვს ტელეფონი და ქალაქი.

## Preview (როგორ უნდა გამოიყურებოდეს აპი)

ეს არის ნამდვილი გაშვება. ის, რაც შენ შეგყავს (`input`), ამ ნიმუშში ისევე ჩანს, როგორც ტერმინალში.

**გაშვება 1:**

```text
1. Add contact
2. Find contact
3. List contacts
4. Quit
Choose: 1
Name: Gabi
Phone: 555-111
City: Tbilisi
Saved Gabi
1. Add contact
2. Find contact
3. List contacts
4. Quit
Choose: 2
Name: Gabi
Gabi: 555-111, Tbilisi
1. Add contact
2. Find contact
3. List contacts
4. Quit
Choose: 3
Gabi - 555-111
1. Add contact
2. Find contact
3. List contacts
4. Quit
Choose: 4
Bye!
```

## რა უნდა შეძლოს აპმა

1. `contacts = {}`; მნიშვნელობა არის dictionary: `contacts[name] = {"phone": ..., "city": ...}`
2. დაწერე 3 ფუნქცია: `add_contact()`, `find_contact()`, `list_contacts()`.
3. მენიუ (4 ხაზი): `1. Add contact`, `2. Find contact`, `3. List contacts`, `4. Quit`, შემდეგ `Choose: `
4. **1** — იკითხე `Name: `, `Phone: `, `City: `; დაბეჭდე `Saved <სახელი>`
5. **2** — იკითხე `Name: `. თუ არსებობს: `<სახელი>: <ტელეფონი>, <ქალაქი>`, თუ არა: `Not found.`
6. **3** — თუ ცარიელია: `No contacts.` თუ არა — თითო ხაზზე `<სახელი> - <ტელეფონი>`
7. **4** — `Bye!` და გასვლა. სხვა რამ: `Wrong choice.`

## ძალიან მნიშვნელოვანი წესები

- `print`-ის ტექსტები უნდა იყოს **ზუსტად** ისეთი, როგორიც ზემოთაა (ინგლისური, იგივე ასოები, იგივე წერტილები).
- `input("...")`-ის ტექსტი შეგიძლია შენ აირჩიო, მას `check.py` არ ამოწმებს.
- გამოიყენე მხოლოდ ის, რაც ისწავლეთ. `import`, `class`, `lambda`, ერთსტრიქონიანი სიები (list comprehension) და სხვა უცნობი ნივთები `check.py`-ს არ მოეწონება.

## ნაბიჯები (რჩევები)

1. ჯერ `contacts` და 3 ფუნქცია (ფუნქციაში dictionary-ს ცვლილება `global` არ სჭირდება — რატომ?).
2. მერე მენიუს ციკლი, რომელიც ფუნქციებს იძახებს.
3. `contacts[name]["phone"]` — ორმაგი გასაღები.

## გაშვება და შემოწმება

```bash
python app.py          # შენი აპის გასაშვებად (ამ საქაღალდეში)
python ../../check.py 11   # შემოწმება
```

ან პროექტის მთავარი საქაღალდიდან: `python check.py 11`
