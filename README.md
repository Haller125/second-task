Учебные задания по Python: Функции и основыВ этом документе представлены решения для восьми задач, охватывающих работу с функциями, аргументами, возвращаемыми значениями и базовой арифметикой.Задание 1: Суммирование уронаЗадача: Вернуть сумму трех параметров в функции triple_attack.def triple_attack(damage_one, damage_two, damage_three):
    # Складываем все три значения и возвращаем результат
    return damage_one + damage_two + damage_three

# Тестовые данные
attack_one = 2
attack_two = 4
attack_three = 3
first_triple_attack_damage = triple_attack(attack_one, attack_two, attack_three)

print("Получаем урон для", attack_one, attack_two, "и", attack_three, "...")
print(first_triple_attack_damage, "очков урона нанесено!")
Задание 2: Исправление возврата значенияЗадача: Исправить функцию get_title, чтобы она возвращала строку вместо вывода в консоль.def get_title(first_name, last_name, job):
    title = first_name + " " + last_name + " the " + job
    # Заменяем print(title) на return title
    return title

# Пример вызова
# test("Frodo", "Baggins", "warrior")
Задание 3: Исправление порядка выполненияЗадача: Исправить ошибку вызова функции до её объявления.def main():
    print("Fantasy Quest загружается...")
    print("Игра запущена!")

# Вызов функции должен происходить ПОСЛЕ её определения
main()
Задание 4: Конвертация температурыЗадача: Реализовать формулу перевода из Фаренгейта в Цельсий: 5/9 * (f - 32).def to_celsius(f):
    # Реализуем математическую формулу
    return (5/9) * (f - 32)

# Тест
# test(100) -> 37.78
Задание 5: Перевод времениЗадача: Перевести часы в секунды (1 час = 3600 секунд).def hours_to_seconds(hours):
    # В одном часе 60 минут, в одной минуте 60 секунд
    return hours * 60 * 60

# Тест
# test(10) -> 36000
Задание 6: Несколько возвращаемых значений (f-строки)Задача: Создать титул и вернуть его вместе с уровнем силы.def become_warrior(full_name, power):
    # Используем f-строку для формирования титула
    title = f"{full_name} the warrior"
    new_power = power
    return title, new_power

# Тест
# test("Frodo Baggins", 5)
Задание 7: Расчет процентов (Проклятие)Задача: Вернуть урон, уменьшенный до 50% и 25%.def curse(weapon_damage):
    lesser_cursed = weapon_damage * 0.5
    greater_cursed = weapon_damage * 0.25
    return lesser_cursed, greater_cursed

# Тест
# test(100) -> 50.0, 25.0
Задание 8: Зачарование и атакаЗадача: Вычислить новый урон, здоровье цели и изменить название оружия.def enchant_and_attack(target_health, damage, weapon):
    # Вычисляем зачарованный урон
    enchanted_damage = damage + 10
    # Вычисляем остаток здоровья
    new_health = target_health - enchanted_damage
    # Создаем новое название оружия
    enchanted_weapon = "enchanted " + weapon
    
    return enchanted_weapon, new_health

# Тест
# test(100, 50, "sword") -> "enchanted sword", 40
