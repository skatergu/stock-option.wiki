# Stock Options Pricing Model and Implementation

September 20, 2020

## Abstract
Options are derivative products because its value is “derived” from that of the underlying stock. Hundreds of option products 
can be derived from one underlying stock. Most finance or trading platforms are using table format to show real time option quotes. 
So options trading may seem overwhelming. This application provides a user friendly graphic interface to present 
real time options quotes and options model price curve. From the price curve, traders can easily locate the option products 
that have potential to trade. 

**Key word:**  Strike price, call / put, Expiration Date, Intrinsic Value, Time Value, Volatility, In the money, Out of the money, At the money

## Introduction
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

    
