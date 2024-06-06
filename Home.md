Explanation:

    Imports and Initialization:
![Cryptohunter drawio](https://github.com/CAUCORASEKO/cryptohunter/assets/156064242/5003f2c8-715c-4271-bd03-9a899daa8145)

        The script starts by importing the necessary libraries: Client from binance.client for interacting with the Binance API, and datetime 
        and timedelta from the datetime module for handling date and time operations.
        It then loads the API key and secret from a separate Secrets.py file to authenticate with the Binance API.

    Creating the Binance Client Instance:
        The Client instance is created using the loaded API key and secret. This instance will be used to make API calls to Binance.

    Retrieving Futures Trading Symbols:
        The script retrieves all futures trading symbols available on Binance by calling the futures_exchange_info method of the Client             
        instance.

    Calculating Volume and Volatility:
        It initializes an empty list, relevant_pairs, to store information about relevant trading pairs.
        The script then iterates through each symbol in the retrieved futures exchange information.
        For each symbol ending with 'USDT', it fetches historical price data for the last 24 hours by calling the futures_klines method.
        It calculates the total volume over the last 24 hours by summing the volumes of each hourly candle.
        It calculates the percentage change in price from 24 hours ago to the last recorded price.
        It appends the symbol, calculated volume, and price change percentage to the relevant_pairs list.

    Sorting and Selecting Top Pairs:
        The script sorts the relevant_pairs list in descending order based on volume and price change percentage.
        It selects the top 6 pairs from the sorted list.

    Printing the Results:
        Finally, the script prints out the 6 most relevant trading pairs based on volume and volatility, displaying their symbols, total 
        volumes, and percentage price changes.


