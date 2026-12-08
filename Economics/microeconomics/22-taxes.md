# Taxes

A per-unit tax is a fixed amount of money $t$ that the state collects on each unit of a good that is sold.

## Market without Taxes

Without taxes, the price tends toward the equilibrium $a$, where the quantity demanded is equal to the quantity supplied, at the price $P^\ast$ and the quantity $Q^\ast$. There the total surplus, which is the consumer surplus of the buyers plus the producer surplus of the sellers, is at its maximum (see [Market Equilibrium of Consumer Goods](15-market-equilibrium-of-consumer-goods.md)).

![](Attachments/market-without-tax.svg)

## Market with a Tax

A tax $t$ per unit separates the price $P_b$ that buyers pay from the price $P_s$ that sellers receive. The difference is the tax wedge, $P_b - P_s = t$. The quantity exchanged falls to $Q_t$, at which the quantity demanded at $P_b$ (point $b$) is equal to the quantity supplied at $P_s$ (point $d$). Thus the tax keeps the market away from the equilibrium without taxes, with $P_b > P^\ast > P_s$ and $Q_t < Q^\ast$.

![](Attachments/market-with-tax.svg)

### Tax Incidence

The tax incidence is the division of the tax between buyers and sellers. On each unit, the buyers pay $P_b - P^\ast$ more and the sellers receive $P^\ast - P_s$ less, and these two parts add up to $t$.

The law sets which side sends the tax to the state, but supply and demand set which side bears it. A tax on the sellers moves the supply curve up by $t$, because it increases the cost of each unit (see [Supply and Demand](14-supply-and-demand.md)), so the new supply curve crosses the demand curve at $b$. A tax on the buyers moves the demand curve down by $t$, so the new demand curve crosses the supply curve at $d$. Both taxes give the same $P_b$, $P_s$, and $Q_t$.

### Tax Incidence and Elasticity

The side with the less elastic curve bears the larger part of the tax (see [Elasticity](21-elasticity.md)). The quantities of both sides fall by the same amount, $Q^\ast - Q_t$, and the less elastic side needs a larger change of its price for this fall. The more elastic side has more alternatives, which are substitutes for the buyers and other uses of their factors for the sellers, so it leaves the market more easily.

For linear curves, with the price elasticity of demand $E_p$ and that of supply $E_s$ at $a$, each side bears a share of the tax in proportion to the elasticity of the other side.

| Side    | Share of the tax        | Bears all the tax if                                                                              |
| :------ | :---------------------- | :------------------------------------------------------------------------------------------------ |
| Buyers  | $\frac{E_s}{E_s + E_p}$ | The demand is perfectly inelastic ($E_p = 0$) or the supply is perfectly elastic ($E_s$ infinite) |
| Sellers | $\frac{E_p}{E_s + E_p}$ | The supply is perfectly inelastic ($E_s = 0$) or the demand is perfectly elastic ($E_p$ infinite) |

![](Attachments/tax-incidence-and-elasticity.svg)

### Surplus and Deadweight Loss

The tax decreases the consumer surplus and the producer surplus. The state gets the tax revenue $t Q_t$, which is the rectangle between the two prices, up to $Q_t$. The table shows the gain or loss of each group for linear curves.

| Units                              | Buyers                                      | Sellers                                     | State    | Total                           |
| :--------------------------------- | :------------------------------------------ | :------------------------------------------ | :------- | :------------------------------ |
| $Q_t$ still exchanged              | $-(P_b - P^\ast) Q_t$                       | $-(P^\ast - P_s) Q_t$                       | $+t Q_t$ | $0$                             |
| $Q^\ast - Q_t$ no longer exchanged | $-\frac{1}{2} (P_b - P^\ast)(Q^\ast - Q_t)$ | $-\frac{1}{2} (P^\ast - P_s)(Q^\ast - Q_t)$ | $0$      | $-\frac{1}{2} t (Q^\ast - Q_t)$ |

On the units that are still exchanged, the tax only transfers surplus from buyers and sellers to the state. On each unit between $Q_t$ and $Q^\ast$, the value to the buyer is above the minimum price of the seller, but by less than $t$, so these marginal buyers and sellers no longer trade and the state collects no tax. Nobody gets this lost gain, which is the deadweight loss of the tax, also called the excess burden. It is the triangle $abd$ between the two curves, as in any market with a quantity below equilibrium (see [Market Equilibrium of Consumer Goods](15-market-equilibrium-of-consumer-goods.md)).

### Deadweight Loss and Elasticity

For linear curves, the fall of the quantity and the deadweight loss are as follows.

$$Q^\ast - Q_t = t \frac{Q^\ast}{P^\ast} \frac{E_s E_p}{E_s + E_p} \qquad DWL = \frac{1}{2} t^2 \frac{Q^\ast}{P^\ast} \frac{E_s E_p}{E_s + E_p}$$

Thus the deadweight loss rises with the square of the tax and with both elasticities. The more elastic the curves, the more the quantity falls for the same tax, so the deadweight loss is larger and the tax revenue is smaller. In the figure, the supply curve is horizontal, so the buyers bear all the tax and only the elasticity of demand sets the fall of the quantity.

![](Attachments/deadweight-loss-and-elasticity.svg)

### Laffer Curve

A rise of the tax increases the revenue from each unit and decreases the number of units, so it has two opposite effects on the tax revenue $t Q_t$. The revenue is zero with no tax and with a tax so high that nobody trades, so between them there is a tax at which the revenue is at its maximum. Above this tax, the quantity falls by a larger percentage than the tax rises, so a higher tax decreases the revenue and still increases the deadweight loss, as with the total revenue along an elastic demand (see [Elasticity](21-elasticity.md)). The curve of the tax revenue against the tax rate is the Laffer curve. The more elastic the demand and the supply, the lower the tax at the maximum. The position of the maximum for real taxes is disputed among economists.

## References

- Curtis, Douglas, and Ian Irvine. 2017. *Principles of Microeconomics*, section 5.4. Lyryx Learning. [Free online edition](https://socialsci.libretexts.org/Bookshelves/Economics/Microeconomics/Principles_of_Microeconomics_(Curtis_and_Irvine)/02%3A_Responsiveness_and_the_Value_of_Markets/05%3A_Welfare_economics_and_externalities/5.04%3A_Taxation_surplus_and_efficiency).
- Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. 2022. *Principles of Microeconomics 3e*, section 5.3. OpenStax. [Free online edition](https://openstax.org/books/principles-microeconomics-3e/pages/5-3-elasticity-and-pricing).
- *Introduction to Economic Analysis*, version 1.0, section 5.1. 2012. Saylor Academy. [Free online edition](https://saylordotorg.github.io/text_introduction-to-economic-analysis/s06-01-effects-of-taxes.html).
- Saez, Emmanuel. 2025. "Incidence and Efficiency Costs of Taxation." Lecture slides, Economics 131, University of California, Berkeley. [Online](https://eml.berkeley.edu/~saez/course131/taxincidence_ch19_new.pdf).
- Wikipedia. "Deadweight Loss." [Online](https://en.wikipedia.org/wiki/Deadweight_loss).
- Wikipedia. "Laffer Curve." [Online](https://en.wikipedia.org/wiki/Laffer_curve).
- Wikipedia. "Tax Incidence." [Online](https://en.wikipedia.org/wiki/Tax_incidence).
