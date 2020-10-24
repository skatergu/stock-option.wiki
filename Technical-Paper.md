# Stock Options Pricing Model and Implementation

September 20, 2020

## Abstract
Options are derivative products because its value is “derived” from that of the underlying stock. Hundreds of option products 
can be derived from one underlying stock. Most finance or trading platforms are using table format to show real time option quotes. 
So options trading may seem overwhelming. This application provides a user friendly graphic interface to present 
real time options quotes and options model price curve. From the price curve, traders can easily locate the option products 
that have potential to trade. 

**Key word:**  Strike price, call / put, Expiration Date, Intrinsic Value, Time Value, Volatility, In the money, Out of the money, At the money

## 1. Introduction
Options are contracts that give the buyers the right, but not the obligation, to either buy or sell an amount of some 
underlying asset at a predetermined price at or before the contract expires. Because of this system, options are considered 
derivative securities - which means their price is derived from something else (from the value of assets like stocks, 
or other underlying instruments). 

**1.1 Option Characters** 

  Trading options is very different from trading stocks because options have distinct characteristics from stocks. The two types of options are calls and puts. When you buy a **call option**, you have the right, but not the obligation, to purchase a stock at a set price, called the **strike price**, any time before the option expires. When you buy a **put option**, you have the right, but not the obligation, to sell a stock at the strike price any time before the expiration date. 

  All stock options expire on a certain date, called the **expiration date**. Options expire at market close on Friday, unless it falls on a market holiday.

  There are also two basic styles of options: American and European. An **American-style option** can be exercised at any time between the date of purchase and the expiration date. An **European-style option** can only be exercised on the expiration date. 

  The price of an option is called the **premium**. The buyer of an option can’t lose more than the initial premium paid for the contract. So the risk to the buyer is limited. The profit potential, on the other hand, is theoretically unlimited.

   When the strike price of a call option is above the current price of the stock, the call is not profitable or **out-of-the-money** since an investor is not going to buy a stock at a higher price than the current market price of the stock. When the call option strike price is below the stock’s price, it’s considered **in-the-money**, since the investor can buy the stock for a lower price than in the current market. Put options are the exact opposite. They are considered out-of-the-money when the strike price is below the stock price. Put options are in-the-money when the strike price is above the stock price.

**1.2 Why trade options?**

  Options give you leverage in your investing. An option contract can give you cheaper exposure to a stock than buying shares outright, magnifying both profits and losses if the stock price moves.

  Options can also reduce risk in your overall portfolio. For instance, you can combine buying a put option to sell stock at a specified price with ownership of the shares themselves. That trade, known as a protective put, gives you the upside if the stock price rises but protects you from a portion of the losses if the stock price falls.

  Options can offer a source of portfolio income. By selling options rather than buying them, you're the one to receive the payment for the option. Even if the option goes unexercised, you get to keep that payment as compensation for having assumed the obligation for the contract.

**1.3 Option trading platform**

  There are many good options trading platforms, E*TRADE, TradeStation, TD Ameritrade, Interactive Brokers, Charles Schwab …  Some option trading platforms also provide Options Trading Simulator. Using a simulator to play with options and see what happens when you make certain moves is a good way to get your feet wet in the exciting, dynamic world of options trading. 

  No matter which trade platform you choose to play or trade options, you check the option quote data from their market data GUI. Most platforms show real time option quotes using table format. It’s hard to find option trading opportunities while you are looking at the quote tables. My application provides a user friendly graphic interface to present real time options quotes and options model price curve. From the price curve, you can easily locate the option products that have potential to trade. 

![Figure 1. Option chain from E*TRADE](https://github.com/skatergu/stock-option/blob/master/images/etradeOptionChain.jpg) \
**Figure 1.** Option Chain from #*TRADE 
    
![Figure 2. AJ option chain](https://github.com/skatergu/stock-option/blob/master/images/smallfitTwoPut.png) \
**Figure 2.** AJ Stock Option Chain with model price curve

## 2. Option Pricing
    
There are many factors that can impact the value of an option’s premium and ultimately, the profitability of an options contract. 

### 2.1 Option pricing parameters
**Current Underlying Stock Price**. When investors buy options, the biggest driver of outcomes is the price movement of the underlying security of stock. Call option buyers of stock options need the underlying stock price to rise, whereas put option buyers need the stock’s price to fall.

**Option Strike Price** is the price at which an underlying stock can be bought or sold when it is exercised. A buyer of an equity call option would want the underlying stock price to be higher than the strike price of the option by expiry. On the other hand, a buyer of a put option would want the underlying stock price to be below the put option strike price by the contract’s expiry.

**Intrinsic Value** is one of the key drivers for an option’s premium. Intrinsic value is the value of any given option would have if it were exercised today. 

	Call Option Intrinsic Value = USC - CS
	Where :
	USC = Underlying Stock’s Current Price
	CS = Call Strike Price
	
	Put Option Intrinsic Value = PS - USC
	Where:
	PS = Put Strike Price

**Time Value.** The time remaining until an option’s expiration has a monetary value associated with it. The more that remains before the option’s expiry, the more time value is embedded in the option’s premium. 

		Time value = Option Price - Intrinsic Value

**Volatility of the stock price**. Volatility is the standard deviation of the return on the stock in a short time. As volatility increases, the chance that the stock will do very well or very poorly increases, so the owner of the call or put benefits.

**The risk-free interest rate.** As interest rates in the economy increase, the expected growth rate of the stock price  tends to increase. The risk-free rate of return refers to the theoretical rate of return of an investment with zero risk.

Examples of How Options Are Priced

![priceing](https://github.com/skatergu/stock-option/blob/master/images/pricing.png) \




