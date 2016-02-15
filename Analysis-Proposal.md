### Identify drop-off reason

  Use Lost Sales data to identify customers who are interested but go to our competitors and assess dropoff reason
 - Different stages
    + Approval to RIC
    + RIC to Cashout
 - Possible reasons
    + APR, term, ATF, monthly payment
    + Vehicle details
    + Dealer reason 
    + Others

### Summarize the results
 + What proportion of drop-off is due to APR/Term, etc
 + Look into segments, like FICO, 

### Modeling analysis
 + Use our own data to build RIC and Cashout model to understand what factors matters in general
      - Need to brainstorm and include actionable variables
      - Include interaction terms to understand whether some factors are more important in some segments
         * Such as Fico * ptr to assess like high fico customers are more sensitive to price change

 + Combine our own data with Lost Sales data and build RIC/Cashout model
      - Add more deal structure related variables

 + Use test data to build model to understand the impact of the treatment factors (best to assess causal effects)

 + Build models to predict if customers care most on APR, term, etc
       - For example: target variable - if customers may dropoff due to APR (use dropoff reason inferred from Lost Sales data)
       - By knowing what each individual customer cares about, we can take more effective action at individual level 
  
 