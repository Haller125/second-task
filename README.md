# Python Practice: Fantasy Quest

Ниже собраны 8 заданий по функциям в Python. Для каждого задания:

- допиши только нужную часть кода;
- не изменяй строки, отмеченные как `Не трогай код ниже этой строки`.

## Задание 1

Нам нужно вычислить общий урон от комбо из трёх атак.

Заверши функцию `triple_attack`, вернув сумму её параметров:
`damage_one`, `damage_two` и `damage_three`.

```python
def triple_attack(damage_one, damage_two, damage_three):
	pass


# Не трогай код ниже этой строки

# Это первая тройная атака
attack_one = 2
attack_two = 4
attack_three = 3
first_triple_attack_damage = triple_attack(attack_one, attack_two, attack_three)

print("Получаем урон для", attack_one, attack_two, "и", attack_three, "...")
print(first_triple_attack_damage, "очков урона нанесено!")
print("=====================================")

# Это вторая тройная атака
attack_four = -1
attack_five = 10
attack_six = 5
second_triple_attack_damage = triple_attack(attack_four, attack_five, attack_six)

print("Получаем урон для", attack_four, attack_five, "и", attack_six, "...")
print(second_triple_attack_damage, "очков урона нанесено!")
print("=====================================")
```

## Задание 2

В функции `get_title` есть проблема.
Она должна сформировать значение `title` и вернуть его вызывающей стороне,
но вместо этого печатает значение в консоль.

Исправь функцию `get_title`:

- верни `title`;
- не печатай его в консоль.

```python
def get_title(first_name, last_name, job):
	title = first_name + " " + last_name + " the " + job
	print(title)


# Не трогай код ниже этой строки

def test(first_name, last_name, job):
	title = get_title(first_name, last_name, job)
	print("Имя:", first_name)
	print("Фамилия:", last_name)
	print("Профессия:", job)
	print("Титул:", title)
	print("=====================================")


test("Frodo", "Baggins", "warrior")
test("Bilbo", "Baggins", "thief")
test("Gandalf", "The Grey", "wizard")
test("Aragorn", "Son of Arathorn", "ranger")
```

## Задание 3

Здесь есть баг.
Похоже, мы пытаемся вызвать функцию до того, как она была объявлена.
Запусти код, прочитай сообщение об ошибке и исправь проблему.

```python
main()


def main():
	print("Fantasy Quest загружается...")
	print("Игра запущена!")
```

## Задание 4

В игре персонажи теряют здоровье из-за теплового истощения.

Игра отслеживает температуру в Фаренгейтах, но нужно показывать её в Цельсиях.
Формула перевода температуры из Фаренгейта (`f`) в Цельсий:

`5/9 * (f - 32)`

Заверши тело функции `to_celsius`.
Она должна возвращать температуру в градусах Цельсия для заданной температуры в Фаренгейтах.

```python
def to_celsius(f):
	pass


# Не трогай код ниже этой строки

def test(f):
	c = round(to_celsius(f), 2)
	print(f, "градусов по Фаренгейту — это", c, "градусов по Цельсию")


test(100)
test(88)
test(104)
test(112)
```

## Задание 5

Нам нужно показывать игрокам текущее время.
Проблема в том, что время хранится в часах, а отображать его нужно в секундах.

Заверши функцию `hours_to_seconds`.
Она должна переводить часы в секунды и возвращать результат.

```python
def hours_to_seconds(hours):
	pass


# Не трогай код ниже этой строки

def test(hours):
	secs = hours_to_seconds(hours)
	print(hours, "часов — это", secs, "секунд")


test(10)
test(1)
test(25)
test(100)
test(33)
```

## Задание 6

### Несколько возвращаемых значений

Функция может возвращать больше одного значения, если разделить их запятыми:

```python
def cast_iceblast(wizard_level, start_mana):
	damage = wizard_level * 2
	new_mana = start_mana - 10
	return damage, new_mana  # возвращаем два значения
```

При вызове функции, которая возвращает несколько значений,
их можно присвоить нескольким переменным:

```python
damage, mana = cast_iceblast(5, 100)
print(f"Урон: {damage}, Оставшаяся мана: {mana}")
# Урон: 10, Оставшаяся мана: 90

one, two = cast_iceblast(5, 100)
print(f"Урон: {one}, Оставшаяся мана: {two}")
# Урон: 10, Оставшаяся мана: 90
```

Заверши функцию `become_warrior`. Она принимает 2 аргумента:

- строку `full_name`;
- целое число `power`.

Она должна вернуть:

- строку `title`;
- целое число `new_power`.

Создай `title`, используя f-строку в формате:

`full_name the warrior`

```python
def become_warrior(full_name, power):
	pass


# Не редактируй код ниже этой строки

def main():
	test("Frodo Baggins", 5)
	test("Bilbo Baggins", 10)
	test("Gandalf The Grey", 9000)


def test(input1, input2):
	result1, result2 = become_warrior(input1, input2)
	print(result1, "имеет уровень силы:", result2)


main()
```

## Задание 7

Заверши функцию `curse`. Она принимает параметр `weapon_damage`
и возвращает два значения:

- урон с малым проклятием (`lesser_cursed`): уменьшить исходный урон с 100% до 50%;
- урон с большим проклятием (`greater_cursed`): уменьшить исходный урон с 100% до 25%.

Большое проклятие сильнее малого, поэтому уменьшает урон сильнее.

Подсказка:

`30% от 50 = 50 * 0.3`

```python
def curse(weapon_damage):
	pass


# Не изменяй код ниже этой строки

def test(weapon_damage):
	print("Базовый урон оружия:", float(weapon_damage))
	print("Накладываем проклятие...")
	lesser_cursed, greater_cursed = curse(weapon_damage)
	print("С малым проклятием урон:", float(lesser_cursed), "ед.")
	print("С большим проклятием урон:", float(greater_cursed), "ед.")
	print("=====================================")


def main():
	test(100)
	test(500)
	test(1000)


main()
```

## Задание 8

Заверши функцию `enchant_and_attack`.
Она создаёт новое зачарованное имя оружия и вычисляет,
сколько урона нанесёт цель.

Функция принимает:

- `target_health`: целое число;
- `damage`: целое число;
- `weapon`: строка.

В теле функции нужно:

1. Вычислить и сохранить зачарованный урон: входной `damage + 10`.
2. Вычислить и сохранить новое здоровье: `target_health - enchanted_damage`.
3. Создать `enchanted_weapon`: входной `weapon` со строкой `"enchanted "` в начале.

Примеры:

- `sword -> enchanted sword`
- `axe -> enchanted axe`

Верни `enchanted_weapon` и `new_health` в таком порядке.

```python
def enchant_and_attack(target_health, damage, weapon):
	pass


# Не изменяй код ниже этой строки

def test(target_health, damage, weapon):
	print(f"У цели {target_health} здоровья.")
	print(f"Базовый урон оружия {weapon}: {damage}... Зачаровываем и атакуем.")
	enchanted_weapon, new_health = enchant_and_attack(target_health, damage, weapon)
	print(f"Цель была атакована оружием: {enchanted_weapon}.")
	print(f"У цели осталось {new_health} здоровья.")
	print("=====================================")


def main():
	test(100, 50, "sword")
	test(500, 100, "axe")
	test(1000, 250, "bow")


main()
```
