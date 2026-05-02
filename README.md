# Calculator-project-
A multi-function calculator built with Python
import math
import requests


# ---------- INPUT HANDLER ----------
def get_float(prompt):
    while True:
        try:
            return float(input(prompt))
        except ValueError:
            print("Enter a valid number like 7 or 7.5")


# ---------- CALCULATOR ----------
def calculator():
    result = get_float("Enter first number: ")
    history = []
    autosave = True

    while True:
        op = input(
            "\nChoose (+, -, *, /, π, √, %, h, r, HS, on/off, q): "
        ).lower()

        if op == "q":
            print("Final result:", round(result, 2))
            break

        elif op == "h":
            print("""
+  addition
-  subtraction
*  multiplication
/  division
π  multiply by pi
√  square root
%  percentage
r  reset
HS history
on/off autosave
q  quit
""")

        elif op == "r":
            result = get_float("Enter new number: ")

        elif op == "on":
            autosave = True
            print("Autosave ON")

        elif op == "off":
            autosave = False
            print("Autosave OFF")

        elif op == "π":
            old = result
            result *= math.pi
            if autosave:
                history.append(f"{old} * π = {result:.2f}")

        elif op == "√":
            if result < 0:
                print("Cannot sqrt negative")
                continue
            old = result
            result = math.sqrt(result)
            if autosave:
                history.append(f"√{old} = {result:.2f}")

        elif op == "%":
            percent = get_float("Enter %: ")
            old = result
            result = result * percent / 100
            if autosave:
                history.append(f"{old} * {percent}% = {result:.2f}")

        elif op == "hs":
            print("\nHistory:" if history else "No history")
            for h in history:
                print(h)
            continue

        else:
            num = get_float("Enter second number: ")

            if op == "+":
                old = result
                result += num

            elif op == "-":
                old = result
                result -= num

            elif op == "*":
                old = result
                result *= num

            elif op == "/":
                if num == 0:
                    print("Cannot divide by zero")
                    continue
                old = result
                result /= num

            else:
                print("Invalid operation")
                continue

            if autosave:
                history.append(f"{old} {op} {num} = {result:.2f}")

        print("Result =", round(result, 2))


# ---------- GENERIC CONVERTER ----------
def convert_units(unit_dict, base_unit):
    value = get_float("Enter value: ")
    from_unit = input(f"From {list(unit_dict.keys())}: ").lower()
    to_unit = input(f"To {list(unit_dict.keys())}: ").lower()

    if from_unit not in unit_dict or to_unit not in unit_dict:
        print("Invalid unit")
        return

    base_value = value * unit_dict[from_unit]
    result = base_value / unit_dict[to_unit]

    print("Converted =", round(result, 4))


# ---------- CONVERTERS ----------
def length_converter():
    units = {
        "km": 1000, "m": 1, "cm": 0.01,
        "mm": 0.001, "mi": 1609.34, "in": 0.0254
    }
    convert_units(units, "m")


def area_converter():
    units = {
        "km2": 1_000_000, "ha": 10_000, "m2": 1,
        "cm2": 0.0001, "mm2": 0.000001,
        "mi2": 2_589_988, "in2": 0.00064516, "yd2": 0.836127
    }
    convert_units(units, "m2")


def volume_converter():
    units = {
        "m3": 1, "cm3": 0.000001, "mm3": 0.000000001,
        "l": 0.001, "cl": 0.00001, "ml": 0.000001,
        "ft3": 0.0283168, "in3": 0.0000163871, "yd3": 0.764555
    }
    convert_units(units, "m3")


def weight_converter():
    units = {
        "kg": 1, "g": 0.001, "mg": 0.000001,
        "ton": 1000, "lb": 0.453592
    }
    convert_units(units, "kg")


def speed_converter():
    units = {
        "m/s": 1, "km/s": 1000, "km/h": 0.277778,
        "c": 299792458, "mph": 0.44704, "in/s": 0.0254
    }
    convert_units(units, "m/s")


def temperature_converter():
    value = get_float("Enter value: ")
    f = input("From (c, f, k): ").lower()
    t = input("To (c, f, k): ").lower()

    if f == "c":
        c = value
    elif f == "f":
        c = (value - 32) * 5/9
    elif f == "k":
        c = value - 273.15
    else:
        print("Invalid")
        return

    if t == "c":
        result = c
    elif t == "f":
        result = (c * 9/5) + 32
    elif t == "k":
        result = c + 273.15
    else:
        print("Invalid")
        return

    print("Converted =", round(result, 2))


def currency_converter():
    try:
        data = requests.get("https://api.exchangerate-api.com/v4/latest/USD").json()
        rates = data["rates"]
    except:
        print("API error")
        return

    amount = get_float("Enter amount: ")
    f = input("From (USD, INR...): ").upper()
    t = input("To (USD, INR...): ").upper()

    if f not in rates or t not in rates:
        print("Invalid currency")
        return

    usd = amount / rates[f]
    result = usd * rates[t]

    print(f"{amount} {f} = {round(result, 2)} {t}")


# ---------- MENU ----------
def main():
    while True:
        choice = input("""
1 Calculator
2 Length
3 Area
4 Volume
5 Weight
6 Speed
7 Temperature
8 Currency
q Quit
Choice: """)

        if choice == "1":
            calculator()
        elif choice == "2":
            length_converter()
        elif choice == "3":
            area_converter()
        elif choice == "4":
            volume_converter()
        elif choice == "5":
            weight_converter()
        elif choice == "6":
            speed_converter()
        elif choice == "7":
            temperature_converter()
        elif choice == "8":
            currency_converter()
        elif choice == "q":
            print("Exit")
            break
        else:
            print("Invalid choice")


main()
