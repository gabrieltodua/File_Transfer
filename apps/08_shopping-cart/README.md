# App 08: Shopping Cart
**საყიდლების კალათა**  ·  სირთულე: ⭐⭐⭐

> დონეები, რაც გჭირდება: **38, 41, 12, 13**. სხვა არაფერი არ გჭირდება.

## მოკლედ

მაღაზიაში 4 პროდუქტია. მომხმარებელი ამატებს კალათაში, ბოლოს კი ჩეკს ხედავს.

## Preview (როგორ უნდა გამოიყურებოდეს აპი)

ეს არის ნამდვილი გაშვება. ის, რაც შენ შეგყავს (`input`), ამ ნიმუშში ისევე ჩანს, როგორც ტერმინალში.

**გაშვება 1:**

```text
Item (or done): apple
How many: 2
Added 2 x apple
Item (or done): bread
How many: 1
Added 1 x bread
Item (or done): apple
How many: 3
Added 3 x apple
Item (or done): banana
We do not sell banana.
Item (or done): done
--- Receipt ---
apple x 5 = 10
bread x 1 = 3
Total: 13
```

**გაშვება 2:**

```text
Item (or done): done
Your cart is empty.
```

## რა უნდა შეძლოს აპმა

1. ფასები dictionary-ში: `{"apple": 2, "bread": 3, "milk": 4, "cheese": 8}`
2. ციკლში იკითხე `Item (or done): `. თუ `done` — გამოდი ციკლიდან.
3. თუ პროდუქტი მაღაზიაშია: იკითხე `How many: ` (`int`), დაამატე ცარიელ `cart` dictionary-ში (თუ უკვე არის, რაოდენობა მიუმატე — `get()` დაგეხმარება) და დაბეჭდე `Added <რაოდენობა> x <პროდუქტი>`
4. თუ პროდუქტი არ არის: `We do not sell <პროდუქტი>.`
5. ციკლის შემდეგ, თუ კალათა ცარიელია: `Your cart is empty.`
6. თუ არა: `--- Receipt ---`, შემდეგ ყოველი პროდუქტისთვის (იმ რიგით, როგორც დაემატა) `<პროდუქტი> x <რაოდენობა> = <ფასი>` და ბოლოს `Total: <ჯამი>`

## ძალიან მნიშვნელოვანი წესები

- `print`-ის ტექსტები უნდა იყოს **ზუსტად** ისეთი, როგორიც ზემოთაა (ინგლისური, იგივე ასოები, იგივე წერტილები).
- `input("...")`-ის ტექსტი შეგიძლია შენ აირჩიო, მას `check.py` არ ამოწმებს.
- გამოიყენე მხოლოდ ის, რაც ისწავლეთ. `import`, `class`, `lambda`, ერთსტრიქონიანი სიები (list comprehension) და სხვა უცნობი ნივთები `check.py`-ს არ მოეწონება.

## ნაბიჯები (რჩევები)

1. dictionary-ები: `prices` და `cart = {}`
2. `cart[item] = cart.get(item, 0) + qty`
3. ჩეკი: `for item in cart:` და `prices[item] * cart[item]`

## გაშვება და შემოწმება

```bash
python app.py          # შენი აპის გასაშვებად (ამ საქაღალდეში)
python ../../check.py 8   # შემოწმება
```

ან პროექტის მთავარი საქაღალდიდან: `python check.py 8`
