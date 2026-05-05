# MODS
Cultivation Bot


once the sells have occurred


This code will cause the mt4 bot to purchase 0.02 lots based off factors listed in this document up to a maximum of 3 purchase orders a week and will sell for a 372.35 % return on the initial investment.

Also create a float parameter using this as a guide line in order to make sure that the account does not go into over draw or risk being liquidated from over leveraging working in conjunction with the 3 order weekly maximum a 4th order can be made but with 1 exception mentioned in (5) clause:


Time Frame: 1 Hour
A -2% red day or clause (3)
The 100 red 100 EMA and the yellow 200 EMA have crossed in bullish cross  when a shorter-term EMA crosses above a longer-term EMA, signaling a potential upward trend and buying opportunity
Price dips below or hits the yellow 200 EMA and if it bounces back up and hits the red 100 EMA a purchase order is made
A 4th order can made if RSI fell below the 30% market and then met the conditions of clause (3) and in the event the RSI has fallen below the 30% mark and meets clause (2) a 0.03 lot purchase should be made instead

This process is repeated until the profit target is met or the drawdown limit/budget is exhausted of which it will then stop and only resume when the conditions established within the float parameter for drawdown maintenance and budget retention are re-fulfilled either but not limited to deposits made to the account increasing trading capital or if available cash increases from position sizes still meeting float parameters.



Float Parameter: (use where you see efficient but not fully necessary, mostly meant for preventing drawdown or over leveraging. Runa Monte-Carlo with this code and concept to ensure the drawdown is stable, use an arbitrary account size that would be suitable.) :

Margin used (CAD): 

Free margin (CAD): 

FreeMarginRatio = Free margin / Equity:

Position + budget:

Total open contracts: 

Clip cost per 0.1 right now (CAD): 

budget remaining (CAD): 


Closeout / stop-out rule: 50%

Bm monthly budget (CAD): 900

Budget:
--------
Bw = Bm / 4

BaseClips = floor(Bw / c)



Macro deltas
------------

ΔDXYw(%) = (DXYthis / DXYlast − 1) × 100

ΔYw(bp) = (Ythis − Ylast) × 100



Macro multiplier (m)
--------------------

if ΔDXYw ≤ −0.5% and ΔYw ≤ −10bp → m = 1.5

if ΔDXYw ≥ +0.5% and ΔYw ≥ +10bp → m = 0.5

else → m = 1.0



Gap factor (g)
-------------------
no gap touch → g = 1.0

first touch this week → g = 2.0

repeat touch in same week → g = 1.0

If 2+ different gaps touched this week → g = 2.5 (cap at 2.5)


Drawdown (DD):
---------------
DD = (PeakEquity − Equity) / PeakEquity


Margin safety:
-------------
FreeMarginRatio = FreeMargin / Equity


Safety gate:
------------
If FreeMarginRatio < 0.50 → r = 0


Drawdown gate (r)
----------------
if DD ≥ 0.40 → r = 0

if 0.35 < DD < 0.40 → r = 0.25

if DD ≤ 0.35 → r = 1.0


Final rule for r:
----------------

r is the minimum of (DD gate, Margin safety gate)

So:

r = min(r_DD, r_margin)


Weekly clips (Nw)
------------------
Nw = floor(BaseClips × m × g × r)

(Optional minimum rule):

If Nw = 0 and r > 0 and monthly budget remaining allows → Nw = 1


After computing Nw:
-----------------------
Week 1 (25% × 4):

DailyClips = split Nw into 4 near-equal integers across Mon Tue Wed Thu.

Normal weeks (40/30/30):

Mon = round(0.40 × Nw)

Wed = round(0.30 × Nw)

Fri = Nw − Mon − Wed



Always ensure:
------------------

total clips ≤ monthly budget remaining / c




Legend:
---------

Bm = monthly budget (CAD) = 900

Bw = weekly budget (CAD) = Bm/4

c = cost per 0.1 clip (CAD) = current actual (30–40)

ΔDXYw = weekly % change in DXY

Ythis, Ylast = US10Y weekly closes in percent

ΔYw(bp) = weekly change in US10Y in basis points

DD = drawdown from peak equity (0–1)

m = macro multiplier

g = gap factor

r = risk gate (DD + margin safety)

Nw = clips to buy this week (0.3 or 0.03 contracts each depends)




 
