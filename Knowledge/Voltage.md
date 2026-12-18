---
aliases:
  - courant electric
  - electric current
  - voltage
---
# Why Japan uses 100V and France uses 230V

The short answer is: **Efficiency in power distribution and the cost of copper wiring.**
France uses $230\text{V}$ because it is **cheaper and more efficient to build and operate** a power grid at that voltage

While 1$100\text{V}$ is much safer in a raw shock scenario, 2$230\text{V}$ is more efficient for delivering power over a long distance and to high-power appliances, which saves significant money on copper infrastructure and reduces wasted energy.
### 1. The Physics Advantage: Reducing Line Loss4

The fundamental reason is rooted in electrical physics, specifically the relationship between **Power (P)**, **Voltage (V)**, and **Current (I)**, and the formula for **Power Loss ($P_{\text{loss}}$)**.

#### The Relationship

1. **Power Formula:** $P = V \times I$ (Power equals Voltage times Current).
    
2. **Loss Formula:** $P_{\text{loss}} = I^2 \times R$ (Power loss is proportional to the square of the Current).
    

#### The Implication

To deliver the **same amount of power ($P$)** to a home (say, $2300\text{W}$ for an electric kettle):

- **In Japan ($100\text{V}$):** The required current is $I = 2300\text{W} / 100\text{V} = 23\text{A}$.
    
- **In France ($230\text{V}$):** The required current is $I = 2300\text{W} / 230\text{V} = 10\text{A}$.
    

Because the current ($I$) required for $230\text{V}$ is **less than half** the current required for $100\text{V}$ (10A vs. 23A), the power lost in the wires is drastically reduced due to the $I^2$ factor.

**The 5$230\text{V}$ system is significantly more efficient at delivering power from the substation to the house.**6

### 2. The Economic Advantage: Saving Copper

Since the $230\text{V}$ system only needs to carry less than half the current of the $100\text{V}$ system for the same power, it requires:

- **Thinner Wires:** High current requires thick copper wiring to prevent overheating and power loss. Low current allows for much thinner (smaller gauge) wiring to be installed throughout the distribution network and inside homes.7
    
- **Cost Savings:** Copper is expensive. Over the massive scale of a national electrical grid, the savings from using less copper wire are monumental. This was a critical factor for European countries rebuilding their infrastructure after the World Wars.
    

### 3. Historical Context: Why Japan is Different

The reason Japan (and North America at $120\text{V}$) is an exception is due to **historical timing and early standardization decisions.**

1. **Edison's Influence:** Early commercial electrical systems were designed by Thomas Edison and focused on DC (Direct Current) at around 8$110\text{V}$ because this was the optimal voltage for the carbon filament incandescent light bulbs he designed.9
    
2. **Japanese Standard:** When Japan began electrifying in the late 19th and early 20th century, they adopted a standard of 10**$100\text{V}$**—which was a slightly refined version of the early low-voltage systems used in both the US and Europe at the time.11
    
3. **The European Switch:** Europe originally also used lower voltages (around 12$110\text{V}$ to 13$120\text{V}$) but realized the massive efficiency and cost benefits of the higher 14$230\text{V}$ AC system.15 Since Europe's infrastructure adoption was slower and much of it was rebuilt after WWII, they made the economic decision to switch to the more efficient $230\text{V}$ standard.
    
4. **Inertia in Japan:** By the time the benefits of 16$230\text{V}$ were globally recognized, Japan (and North America) had already built out a massive amount of infrastructure and millions of appliances (toasters, irons, motors, etc.) designed for 17$100\text{V}$ (or 18$120\text{V}$).19 The prohibitive cost of converting every single power plant, transformer, wire, and appliance meant they stuck with their established, low-voltage system.
    

In short, France uses $230\text{V}$ because it is **cheaper and more efficient to build and operate** a power grid at that voltage, even though it is inherently less safe to touch than Japan's $100\text{V}$ system.

# How dangerous is 230V compared to 100V

That is an excellent technical question. While both 1$100\text{V}$ and 2$230\text{V}$ can be lethal under the right (or wrong) circumstances, the 3**$230\text{V}$ system is disproportionately more dangerous** than the 4$100\text{V}$ system due to how current, voltage, and human body resistance interact.

### 1. The Fundamental Principle: Current is the Killer6

The common adage in electrical safety is: **Voltage pushes, but Current kills.7**

The lethal effect of an electric shock is determined by the amount of electrical current (Amperes, or Amps) that flows through vital organs (like the heart or lungs), and the duration of that flow.8

- **Fatal Current Level:** As little as $50\text{mA}$ to $150\text{mA}$ (milliamps, or $0.05\text{A}$ to $0.15\text{A}$) of AC current passing through the chest is often enough to cause **Ventricular Fibrillation**—an uncontrolled, ineffective twitching of the heart that leads to death.
    
- **"Can't Let Go" Current:** Currents above about 9$10\text{mA}$ to 10$20\text{mA}$ can cause the muscles (especially in the hand) to contract so severely that the person cannot voluntarily release the conductor.11 This significantly increases the duration of the shock, which increases the likelihood of death.
    

### 2. The Role of Voltage (Ohm's Law)

Voltage (V) is the "pressure" that drives the lethal current (I) through the resistance (R) of the human body, according to **Ohm's Law**:

$$I = \frac{V}{R}$$

The key variable here is the **Human Body Resistance (R)**, which can vary wildly:

|**Condition**|**Resistance (R)**|
|---|---|
|**Dry, Calloused Skin**|$\approx 100,000 \Omega$ to $500,000 \Omega$|
|**Wet Skin**|$\approx 1,000 \Omega$ to $5,000 \Omega$|
|**Skin Punctured/Broken**|$\approx 500 \Omega$ (Internal body resistance)|

#### Calculating the Lethal Current for $100\text{V}$ vs. $230\text{V}$

Assuming a highly dangerous, but realistic, worst-case scenario where a child's skin is wet or broken and the total resistance pathway through the body is $R = 5,000 \Omega$:

- Japan ($100\text{V}$):
    
    $$I = \frac{100\text{V}}{5,000 \Omega} = 0.02\text{A} = 20\text{mA}$$
    
    This current is above the "can't let go" threshold and reaches the lower end of the severe shock / respiratory paralysis zone. It is dangerous.
    
- France ($230\text{V}$):
    
    $$I = \frac{230\text{V}}{5,000 \Omega} = 0.046\text{A} = 46\text{mA}$$
    
    This current is more than double the $100\text{V}$ shock and is extremely close to the lethal $50\text{mA}$ ventricular fibrillation threshold.
    

**In the same, highly conductive scenario, the $230\text{V}$ shock delivers $2.3$ times the current of the $100\text{V}$ shock, placing it much deeper into the range of immediate lethality.**

### 3. Key Physiological Differences

Beyond the raw current, the higher voltage also increases danger in two critical ways:

#### A. The "Hold-On" Effect

As noted by safety experts, $230\text{V}$ is sufficient to cause severe, sustained **tetanic muscle contraction** (muscle "lock-up"). Because the current is $2.3$ times higher, the contraction is stronger, making it nearly impossible for a child (or an adult) to pull away from the source. The longer the contact, the higher the chance of fatality.12

#### B. Skin Breakdown

Higher voltage also breaks down the skin's resistance (the body's main defense) much faster and more effectively.13 As the skin burns or the voltage forces current through the high-resistance layer, the overall resistance ($R$) drops rapidly, causing the current ($I$) to **surge dramatically** and quickly reach fatal levels. This effect is much more pronounced at $230\text{V}$ than at $100\text{V}$.

In summary, the $230\text{V}$ system is significantly more dangerous because:

1. **Direct Current Increase:** It delivers $2.3$ times the current compared to $100\text{V}$ under identical conditions.
    
2. **Lethality Proximity:** This higher current places the shock much closer to, or above, the level required to stop the heart (fibrillation).
    
3. **Physical/Chemical Effects:** The higher pressure ($V$) is far more effective at causing muscle lock-up and rapidly breaking down the protective skin layer, leading to prolonged, massive surges of current.


# Search for more
- Togoda: https://togoda.com/search?query=Voltage
- Google: https://www.google.com/search?q=Voltage
- Google FR: https://www.google.fr/search?q=Voltage
- Yahoo Japan: https://search.yahoo.co.jp/search?p=Voltage
- Brave: https://search.brave.com/search?q=Voltage
- DuckDuckGo: https://duckduckgo.com/?q=Voltage
- Yandex: https://yandex.com/search/?text=Voltage
- Bing: https://www.bing.com/search?q=Voltage

- Reddit: https://www.reddit.com/search/?q=Voltage
- Quora: https://www.quora.com/search?q=Voltage
- Wikipedia: https://www.wikipedia.org/wiki/Voltage
- Internet Archive: https://archive.org/search?query=Voltage
- Anna's Archive: https://annas-archive.se/search?q=Voltage

[Ask AIs](https://tenbin.ai/workspace)
[Ask Perplexity](https://www.perplexity.ai/)
[Ask ChatGPT Search](https://chatgpt.com/?hints=search)
[Ask French SearXNG](https://searx.ox2.fr/search)  ([other SearXNG instances](https://searx.space/))

***
Nodes: 
***
Tags: 
