# ideal-chainsaw
from polygon import RESTClient import pandas as pd import time  # Initialize (API key pre-configured in some envs; otherwise get free key at polygon.io) client = RESTClient()  def get_data(ticker="AAPL", days=30):     aggs = list(client.list_aggs(ticker=ticker, multiplier=1, 
