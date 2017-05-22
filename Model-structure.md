# structure
1. Run server 
2. Navigate to start page: 
1. offers user choice to select or create a scenario 
   1. Create – parameters stored in a new table or set of tables in the database. Loop back to 2. 
   2. Select- parameters for the chosen scenario are retrieved from the database progress to 3. 
3. Generate starting balance sheets (conventional and non-financial) (Initialise) 
4. Start repetitions loop (using initial balance sheets)(Reps) 
    5. Start yearly loop (iterate using finishing balances of previous year) (Year) 
        1. Start monthly loop (iterate using finishing balances of previous month) (Month) 
            1. Generate random weather (monthly average) for current month based on climate parameters provided. (WeatherGen) 
            2. Run crop process (effect depends on weather, month, current crop status, and other balances) – this will affect various balances, cash flow, monthly profit and crop gross margins.(maize.monthly) 
            3. Run forage crop process (similar to main crop process)(forage.monthly) 
            4. Run livestock process (depends on weather, month, current livestock status, and other balances) – livestock will be divided into separate herds including beef calves, followers, and dairy herd. – this will affect various balances, cash flow, monthly profit and livestock gross margins. (dairy.monthly) 
            5. Run other processes necessary to update balances, cash flow, and profit and loss account. (financials.monthly) 
            6. If not the last month of the year go back to 4.i.a 
        2. Carry out end of year adjustments – e.g. depreciation, reinvestment (financials.capital) 
        3. If not the end of the simulation period go back to 4.i 
    6. generate summary data (Sumarise) 
    7. if not the last repetition go back to 4 
8. generate graphs and figures e.g. frequency histogram of profit; correlation between rainfall in a given month and yield etc. (Analyse) 
9. present results to the user (Present) 
