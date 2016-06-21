Welcome to the saphy wiki! Changed your wiki

**Saphy Team Tasklist**
***

1. Simulation work
 * a) Decision of what style of trees to simulate using pyhdynR, i.e. what outbreak patterns they need to represent.
   + Two distinct SIR dynamics that could show local vs population level epidemics, and what sampling from these epdemics produces trees that are indicative of different styles of outbreak. 
 * b) Bundled simulation function using above to produce set of simulation trees for analysis
2. Statistical metric creation
 * a) Outlining which time tree manipulations will be used and what they hope to show, e.g. evidence of admixture, pathogen change, multiple seeding events etc
   + tree trimming function for branch lengths with each new sequence
    + treeimbalance rneher package which computes the local branching index. This is a metric which shows local areas that present 
     + average change of node depth over time
 * b) Function creation to produce related metrics for the above
 * c) Threshold creation from aggregation of function outputs
 * d) Automated report creation function
3. How the new time trees are generated
4. Testing metrics on simulation work
 * a) MCMC parameter searching for fine tuned metric threshold that isolates the outbreak features we want to show
5. Application towards sample data sets
6. Shiny Bundling