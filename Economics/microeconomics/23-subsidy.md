# Subsidy

A per-unit subsidy is a fixed amount of money $s$ that the state pays on each unit of a good that is sold. It is a negative tax, so its effects are those of a tax in the opposite direction (see [Taxes](22-taxes.md)).

## Market with a Subsidy

A subsidy $s$ per unit separates the price $P_s$ that sellers receive from the price $P_b$ that buyers pay. The difference is the subsidy wedge, $P_s - P_b = s$, which the state pays. The quantity exchanged rises to $Q_s$, at which the quantity demanded at $P_b$ (point $b$) is equal to the quantity supplied at $P_s$ (point $d$). Thus the subsidy keeps the market away from the equilibrium $a$ without subsidies, with $P_s > P^\ast > P_b$ and $Q_s > Q^\ast$.

![](Attachments/market-with-subsidy.svg)

### Subsidy Incidence

The subsidy incidence is the division of the subsidy between buyers and sellers. On each unit, the buyers pay $P^\ast - P_b$ less and the sellers receive $P_s - P^\ast$ more, and these two parts add up to $s$.

The law sets which side receives the payment of the state, but supply and demand set which side gets the benefit. A subsidy to the sellers moves the supply curve down by $s$, because it decreases the cost of each unit (see [Supply and Demand](14-supply-and-demand.md)), so the new supply curve crosses the demand curve at $b$. A subsidy to the buyers moves the demand curve up by $s$, so the new demand curve crosses the supply curve at $d$. Both subsidies give the same $P_b$, $P_s$, and $Q_s$, and only the market price is different, which is $P_b$ with a subsidy to the sellers and $P_s$ with a subsidy to the buyers. For example, if the state repays the patients a part of their medical costs, the patients pay and the providers receive the same net prices as with an equal subsidy to the providers.

### Subsidy Incidence and Elasticity

The side with the less elastic curve gets the larger part of the subsidy (see [Elasticity](21-elasticity.md)). The quantities of both sides rise by the same amount, $Q_s - Q^\ast$, and the less elastic side needs a larger change of its price for this rise. Thus the side that bears the larger part of a tax also gets the larger part of a subsidy.

For linear curves, with the price elasticity of demand $E_p$ and that of supply $E_s$ at $a$, each side gets a share of the subsidy in proportion to the elasticity of the other side.

| Side    | Share of the subsidy    | Gets all the subsidy if                                                                           |
| :------ | :---------------------- | :------------------------------------------------------------------------------------------------ |
| Buyers  | $\frac{E_s}{E_s + E_p}$ | The demand is perfectly inelastic ($E_p = 0$) or the supply is perfectly elastic ($E_s$ infinite) |
| Sellers | $\frac{E_p}{E_s + E_p}$ | The supply is perfectly inelastic ($E_s = 0$) or the demand is perfectly elastic ($E_p$ infinite) |

![](Attachments/subsidy-incidence-and-elasticity.svg)

### Surplus and Deadweight Loss

The subsidy increases the consumer surplus and the producer surplus. The state pays the cost $s Q_s$, which is the rectangle between the two prices, up to $Q_s$. The table shows the gain or loss of each group for linear curves.

| Units                                  | Buyers                                      | Sellers                                     | State               | Total                           |
| :------------------------------------- | :------------------------------------------ | :------------------------------------------ | :------------------ | :------------------------------ |
| $Q^\ast$ exchanged without the subsidy | $+(P^\ast - P_b) Q^\ast$                    | $+(P_s - P^\ast) Q^\ast$                    | $-s Q^\ast$         | $0$                             |
| $Q_s - Q^\ast$ exchanged only with it  | $+\frac{1}{2} (P^\ast - P_b)(Q_s - Q^\ast)$ | $+\frac{1}{2} (P_s - P^\ast)(Q_s - Q^\ast)$ | $-s (Q_s - Q^\ast)$ | $-\frac{1}{2} s (Q_s - Q^\ast)$ |

On the units that are also exchanged without the subsidy, the subsidy only transfers money from the state to buyers and sellers. On each unit between $Q^\ast$ and $Q_s$, the minimum price of the seller is above the value to the buyer, but by less than $s$, so these marginal buyers and sellers trade only because the state pays the difference. Thus the cost of the subsidy is more than the gains of the buyers and the sellers, and the difference is the deadweight loss of the subsidy. It is the triangle $adb$ between the two curves, which is the value of the lost resources, as in any market with a quantity above equilibrium (see [Market Equilibrium of Consumer Goods](15-market-equilibrium-of-consumer-goods.md)).

The state collects the cost of the subsidy with taxes, which have their own deadweight loss, so the total loss is more than this triangle.

### Deadweight Loss and Elasticity

For linear curves, the rise of the quantity and the deadweight loss are as follows.

$$Q_s - Q^\ast = s \frac{Q^\ast}{P^\ast} \frac{E_s E_p}{E_s + E_p} \qquad DWL = \frac{1}{2} s^2 \frac{Q^\ast}{P^\ast} \frac{E_s E_p}{E_s + E_p}$$

Thus the deadweight loss rises with the square of the subsidy and with both elasticities. The more elastic the curves, the more the quantity rises for the same subsidy, so the deadweight loss and the cost for the state are larger. If one curve is perfectly inelastic, the quantity does not change, so the subsidy is only a transfer to that side, without deadweight loss.

The tax revenue has a maximum, but the cost $s Q_s$ has none. It rises more than in proportion to the subsidy, because the payment on each unit and the number of units both rise.

## References

- Monaco, Andrew. *Behavior and Choice: EC 102*, section 6.2. University of Puget Sound. [Free online edition](https://econ102txt.pugetsound.edu/sec_taxes-and-subsidies.html).
- Watkins, Thayer. "The Impact of an Excise Tax or Subsidy on Price." San José State University, Department of Economics. [Archived copy](https://web.archive.org/web/20160623042726/http://www.sjsu.edu/faculty/watkins/taximpact.htm).
- Wikipedia. "Effect of Taxes and Subsidies on Price." [Online](https://en.wikipedia.org/wiki/Effect_of_taxes_and_subsidies_on_price).
- Wikipedia. "Marginal Cost of Public Funds." [Online](https://en.wikipedia.org/wiki/Marginal_cost_of_public_funds).
- Wikipedia. "Subsidy." [Online](https://en.wikipedia.org/wiki/Subsidy).
