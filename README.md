# LoL MMR vs LP Distribution (Hypothetical Summary)
    
    > **Note:** This is a transcribed summary from a screenshot. Any numeric MMR values and cutoffs below are **hypothetical** and used for illustration.
    
    ## Key Takeaways
    
    - **Visible LP/tier distribution is not normal** by design. It is bounded, tiered, periodically reset, and corrected to track hidden MMR. This creates clustering ("lumps") at tier boundaries rather than a smooth curve.
    - **Hidden MMR/Elo** in a large competitive pool **tends to be approximately normal (bell-shaped)**, even though Riot does not publish raw MMR distributions.
    - Therefore, **LP looking "non-normal" does not imply the system is "wrong."** LP is a display layer, not the underlying rating.
    
    ## Hypothetical MMR Model Used
    
    Assume a normal distribution:
    
    - **MMR ~ N(1500, 300)**
    
    ### Example Percentiles
    
    - **50% (median): 1500**
    - **75%: 1702**
    - **90%: 1884**
    - **95%: 1993**
    - **97%: 2064**
    - **99%: 2198**
    - **99.3% (top 0.7%): 2235**
    
    Formula:
    
    `MMR = μ + z * σ`
    
    ## Hypothetical "Challenger" Cutoff
    
    Using the same model and defining Challenger as **top 0.01%**:
    
    - **Percentile: 99.99%**
    - **z = 3.72**
    - **Challenger Elo = 2616**
    
    ## Context
    
    - Riot does **not** publish MMR distributions, so any numeric MMR cutoffs are hypothetical.
    - Public rank/LP distributions are not reliable proxies for MMR shape because LP is a tiered display layer.
