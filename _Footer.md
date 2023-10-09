def getDataPoint():
    # Получите данные о ценах акций A и B
    stock_name = "A"
    bid_price = 100.0
    ask_price = 101.0
    stock_price = (bid_price + ask_price) / 2
    return (stock_name, bid_price, ask_price, stock_price)

def getRatio(price_a, price_b):
    # Вычислите соотношение цен
    return price_a / price_b

def Main():
    # Основная логика
    stock_name, bid_price, ask_price, stock_price = getDataPoint()
    print(f"Stock: {stock_name}, Bid Price: {bid_price}, Ask Price: {ask_price}, Stock Price: {stock_price}")

    stock_name_b, bid_price_b, ask_price_b, stock_price_b = getDataPoint()
    print(f"Stock: {stock_name_b}, Bid Price: {bid_price_b}, Ask Price: {ask_price_b}, Stock Price: {stock_price_b}")

    ratio = getRatio(stock_price, stock_price_b)
    print(f"Ratio: {ratio}")

# Запустите основную функцию
Main()
