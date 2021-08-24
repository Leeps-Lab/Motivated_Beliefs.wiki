#Player

## Variables 

###     pranking
> Player ranking
###     iqranking 
> Iq ranking
###     profit 
> Players profit
###     contingent_trading_profit_G = models.IntegerField()
> profit if the state is good 
###     contingent_trading_profit_B = models.IntegerField()
> profit if the state is bad
###     contingent_total_payoff_G = models.IntegerField()
> Payoff if the state is good
###     contingent_total_payoff_B = models.IntegerField()
> Payoff if the state is bad 
###     total_payoff 
> total payoff for player
###     payment_signal1 = models.IntegerField()
###     world_state 
> World State
###     signal1_black 
> The number of black balls
###     signal1_white 
> The number of white balls
###     signal_nature
> signal high or low(1,0)
###     total_black
> Total black balls among all players, used for for Bayesian calculations 
###     total_white
> Total white balls among all players, used for for Bayesian calculations 
###     Question_1_pre_int_ns
> Question 1 for pre survey without signal as Integer
###     Question_1_pre_int_s
> Question 1 for pre survey with signal as Integer
###     Question_1_post_int
> Question 1 for post survey as Integer 
###     total_black_low = models.IntegerField()
###     total_black_high = models.IntegerField()
###     Question_1_payoff_pre_ns = models.IntegerField(initial=0)
> Payoff from Question 1 for pre survey without signal 
###     Question_2_payoff_pre_ns = models.IntegerField(initial=0)
> Payoff from Question 2 for pre survey without signal
###     Question_3_payoff_pre_ns = models.IntegerField(initial=0)
> Payoff from Question 3 for pre survey without signal
###     Question_1_payoff_pre_s = models.IntegerField(initial=0)
> Payoff from Question 1 for pre survey with signal 
###     Question_2_payoff_pre_s = models.IntegerField(initial=0)
> Payoff from Question 2 for pre survey with signal
###     Question_3_payoff_pre_s = models.IntegerField(initial=0)
> Payoff from Question 3 for pre survey with signal
###     Question_1_payoff_post = models.IntegerField(initial=0)
> Payoff from Question 1 for post survey
###     Question_2_payoff_post = models.IntegerField(initial=0)
> Payoff from Question 2 for post survey
###     Question_3_payoff_post = models.IntegerField(initial=0)
> Payoff from Question 3 for post survey
###     survey_avg_pay
> average survey payoff for player 
###     asset_value = models.IntegerField()
###     payoff_from_trading = models.IntegerField()
###     shares = models.IntegerField()
###     average_payoff = models.IntegerField()
###     hi = models.IntegerField()
###     color = models.IntegerField()
###     pair = models.IntegerField()

## Methods 

### set_profit
> set the profit for each player after trading
### get_profit
> gets profit
### set_total_payoff
> sets the total payoff for each player players 