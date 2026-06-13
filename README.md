# Codealpha_projectname-stock
# Step 1: Predefined stock prices
stocks = {
    "AAPL": 180,
    "TSLA": 250,
    "GOOG": 2800,
    "MSFT": 300
}

total_investment = 0

print("Stock Portfolio Tracker")

# Step 2: User input
while True:
    stock_name = input("Enter stock name (or 'done' to finish): ").upper()

    if stock_name == "DONE":
        break

    if stock_name in stocks:
        quantity = int(input("Enter quantity: "))
        price = stocks[stock_name]

        investment = price * quantity
        total_investment += investment

        print(f"{stock_name} added! Value = {investment}")
    else:
        print("Stock not found!")

# Step 3: Final result
print("\n Total Investment Value =", total_investment)
