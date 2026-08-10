numbers = [10, 20, 10, 30, 20, 40, 30]

unique = []

for n in numbers:
    if n not in unique:
        unique.append(n)

print(unique)

numbers = [10, 20, 10, 30, 20, 10]

frequency = {}

for n in numbers:
    frequency[n] = frequency.get(n, 0) + 1

print(frequency)


numbers = [10, 20, 10, 30, 20, 10]

frequency = {}

for n in numbers:
    frequency[n] = frequency.get(n, 0) + 1

most_frequent = max(frequency, key=frequency.get)

print("Most frequent element:", most_frequent)

numbers = [10, 20, 10, 30, 20, 10]

frequency = {}

for n in numbers:
    frequency[n] = frequency.get(n, 0) + 1

least_frequent = min(frequency, key=frequency.get)

print("Least frequent element:", least_frequent)

numbers = [10, 20, 30, 40, 50]

element = 30

if element in numbers:
    print("Element exists")
else:
    print("Element does not exist")


numbers = [10, 20, 30, 40, 50]

element = 40
position = -1

for i in range(len(numbers)):
    if numbers[i] == element:
        position = i
        break

print("Index:", position)


list1 = [10, 20, 30]
list2 = [40, 50, 60]

merged = list1 + list2

print(merged)
list1 = [10, 20, 30, 40]
list2 = [30, 40, 50, 60]

common = []

for n in list1:
    if n in list2 and n not in common:
        common.append(n)

print(common)


list1 = [10, 20, 30, 40]
list2 = [30, 40, 50]

result = []

for n in list1:
    if n not in list2:
        result.append(n)

print(result)


numbers = [10, 20, 30, 40, 50]

rotated = numbers[1:] + numbers[:1]

print(rotated)

numbers = [10, 20, 30, 40, 50]

rotated = numbers[-1:] + numbers[:-1]

print(rotated)


numbers = [10, 20, 30, 40, 50]
k = 2

k = k % len(numbers)

rotated = numbers[-k:] + numbers[:-k]

print(rotated)



numbers = [50, 20, 40, 10, 30]

for i in range(len(numbers)):
    for j in range(0, len(numbers) - i - 1):
        if numbers[j] > numbers[j + 1]:
            numbers[j], numbers[j + 1] = numbers[j + 1], numbers[j]

print(numbers)


numbers = [10, 20, 30, 40, 50]

is_sorted = True

for i in range(len(numbers) - 1):
    if numbers[i] > numbers[i + 1]:
        is_sorted = False
        break

if is_sorted:
    print("List is sorted")
else:
    print("List is not sorted")





numbers = [10, 20, 30, 40, 50, 60]

mid = len(numbers) // 2

first_half = numbers[:mid]
second_half = numbers[mid:]

print("First half:", first_half)
print("Second half:", second_half)
