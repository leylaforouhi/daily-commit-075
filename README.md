def is_even_or_odd(number):
    return "even" if number % 2 == 0 else "odd"

if __name__ == "__main__":
    num = 75
    print(f"The number {num} is {is_even_or_odd(num)}.")
