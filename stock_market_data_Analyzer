import numpy as np
import pandas as pd

df=pd.read_csv("stock_data.csv")
df["Date"]=pd.to_datetime(df["Date"])
df.set_index("Date",inplace=True)

print(df.head())
# this for  finding daily return in %
df["Daily_Return"] = df["Close"].pct_change()



print("daily Returns in persantage")
print(df)

df["MA_3"] = df["Close"].rolling(window=3).mean()
df["MA_5"] =df["Close"].rolling(window=5).mean()
df["MA_10"]=df["Close"].rolling(window=10).mean()
volatility = np.std(df["Daily_Return"].dropna())
print("Volatility:", volatility)

df["profit_loss"]= df["Close"] - df["Close"].iloc[0]
print(df[["Close","profit_loss"]])


