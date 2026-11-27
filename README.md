import random
while True: 
   a = random.randint(1, 6)
   b = random.randint(1, 6)
   sum = a + b
     print("Первый кубик", a)
     print("Второй кубик", b)
     print("сумма" sum)
   if a == b:
     print("дубли!")
     n = input("бросить ещё? (да/нет):" ).strip().lower()
     if n != "да":
        print("игра окончена!")
        break
   elif sum == 7 or sum 11:
     print("джекпот!")
     n: = input("бросить ещё? (да/нет):" ).strip().lower()
   if n != "да":
             print("игра окончена!")
             break
else:
    print("обычный ход")
    a = input("бросить еще?(да/нет): ").strip().lower
    if n != "да":
     print("игра окончена!")
break 
