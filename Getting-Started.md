##Prerequisites
MatlabStan has the following dependencies:

1. C++ compiler
2. [CmdStan](http://mc-stan.org/cmdstan.html): 2.0.1 or greater
3. [MatlabProcessManager](https://github.com/brian-lau/MatlabProcessManager/):  0.3.0 or greater

The first two are covered in detail for different platforms in the [Stan Manual](https://github.com/stan-dev/stan/releases/download/v2.1.0/stan-reference-2.1.0.pdf) (Section 2 and Appendix B).

[MatlabProcessManager](https://github.com/brian-lau/MatlabProcessManager/) is a single Matlab file; installation simply add it to your Matlab path.

##Installation
MatlabStan is written in pure Matlab. To install:

1. Obtain a copy [here](https://github.com/brian-lau/MatlabStan/archive/master.zip) or clone the repo.
2. Add the resulting folder to your Matlab path.
3. Edit the file `stan_home.m` in the `+mstan` directory to point to the parent folder of your CmdStan installation.

###Optional
Installing Steve Eddins's [linewrap](http://www.mathworks.com/matlabcentral/fileexchange/9909-line-wrap-a-string) function is useful for dealing with unwrapped messages. His [xUnit test framework](http://www.mathworks.com/matlabcentral/fileexchange/22846-matlab-xunit-test-framework) is required if you want to run the unit tests.

##Using MatlabStan

### Example: eight schools
This is a classic example from Section 5.5 of [Gelman et al (2003)](http://stat.columbia.edu/~gelman/book/). The following can be compared to the [Rstan](https://github.com/stan-dev/rstan/wiki/RStan-Getting-Started) and [Pystan](https://github.com/stan-dev/pystan/blob/develop/README.rst) versions.
```
schools_code = {
   'data {'
   '    int<lower=0> J; // number of schools '
   '    real y[J]; // estimated treatment effects'
   '    real<lower=0> sigma[J]; // s.e. of effect estimates '
   '}'
   'parameters {'
   '    real mu; '
   '    real<lower=0> tau;'
   '    real eta[J];'
   '}'
   'transformed parameters {'
   '    real theta[J];'
   '    for (j in 1:J)'
   '    theta[j] <- mu + tau * eta[j];'
   '}'
   'model {'
   '    eta ~ normal(0, 1);'
   '    y ~ normal(theta, sigma);'
   '}'
};
  
schools_dat = struct('J',8,...
                     'y',[28 8 -3 7 -1 1 18 12],...
                     'sigma',[15 10 16 11 9 11 10 18]);

fit = stan('model_code',schools_code,'data',schools_dat);

print(fit);

eta = fit.extract('permuted',true).eta;
mean(eta)

```
Stan models can also be defined using a file. For example, download the file [`eight_schools.stan`](https://raw2.github.com/brian-lau/MatlabStan/master/Tests/eight_schools.stan) into your working directory and use the following call:
```
fit1 = stan('file','eight_schools.stan','data',schools_dat,'iter',1000,'chains',4);
```
Once a model is fitted, we can reuse the result as an input to `stan` with other data or settings. This saves us from having to compile the C++ code again (see also ). For example, if we want to sample more iterations:
```
fit2 = stan('fit',fit1,'data',schools_dat,'iter',10000,'chains',4);
```
The `stan` function returns a `StanFit` object, which contains samples from the posterior distribution. `StanFit` objects possess a number of methods, including `print`, `traceplot` and `extract`. For example, a summary of the posterior samples as well as the log-posterior (which has the name `lp__`) is obtained using
```
print(fit2);
```
which should look something like this:
```
Inference for Stan model: eight_schools_model
4 chains: each with iter=(5000,5000,5000,5000); warmup=(0,0,0,0); thin=(1,1,1,1); 20000 iterations saved.
Warmup took (0.16, 0.18, 0.22, 0.20) seconds, 0.77 seconds total
Sampling took (0.29, 0.30, 0.30, 0.25) seconds, 1.1 seconds total
                    Mean     MCSE  StdDev        5%       50%    95%  N_Eff  N_Eff/s    R_hat
lp__            -4.8e+00  4.0e-02     2.6  -9.4e+00  -4.6e+00  -0.92   4364     3828  1.0e+00
accept_stat__    7.2e-01  7.0e-02    0.30   3.4e-02   8.5e-01    1.0     19       16  1.1e+00
stepsize__       4.7e-01  5.3e-02   0.075   3.7e-01   4.9e-01   0.58    2.0      1.8  1.5e+13
treedepth__      1.7e+00  1.8e-01    0.61   0.0e+00   2.0e+00    2.0     11     10.0  1.1e+00
n_divergent__    8.7e-03  1.7e-03   0.093   0.0e+00   0.0e+00   0.00   3095     2715  1.0e+00
mu               8.0e+00  9.4e-02     5.1  -9.5e-02   7.9e+00     16   2970     2605  1.0e+00
tau              6.7e+00  1.0e-01     5.5   5.3e-01   5.5e+00     17   2873     2520  1.0e+00
eta[1]           4.0e-01  9.1e-03    0.93  -1.2e+00   4.1e-01    1.9  10496     9206  1.0e+00
eta[2]          -2.7e-03  8.9e-03    0.87  -1.4e+00  -7.3e-03    1.4   9545     8372  1.0e+00
eta[3]          -2.0e-01  9.0e-03    0.93  -1.7e+00  -2.2e-01    1.4  10578     9279  1.0e+00
eta[4]          -3.2e-02  8.4e-03    0.89  -1.5e+00  -3.3e-02    1.4  11090     9727  1.0e+00
eta[5]          -3.5e-01  8.8e-03    0.87  -1.8e+00  -3.7e-01    1.1   9694     8503  1.0e+00
eta[6]          -2.2e-01  9.1e-03    0.90  -1.6e+00  -2.4e-01    1.3   9764     8564  1.0e+00
eta[7]           3.5e-01  8.7e-03    0.87  -1.1e+00   3.7e-01    1.7  10018     8787  1.0e+00
eta[8]           5.5e-02  8.9e-03    0.93  -1.5e+00   5.6e-02    1.6  10972     9624  1.0e+00
theta[1]         1.1e+01  1.0e-01     8.3   2.2e-01   1.0e+01     27   6320     5544  1.0e+00
theta[2]         7.9e+00  6.3e-02     6.3  -2.2e+00   7.8e+00     18  10076     8838  1.0e+00
theta[3]         6.1e+00  8.9e-02     7.8  -7.3e+00   6.6e+00     18   7582     6651  1.0e+00
theta[4]         7.7e+00  6.6e-02     6.6  -3.2e+00   7.7e+00     19   9987     8760  1.0e+00
theta[5]         5.1e+00  6.4e-02     6.4  -6.2e+00   5.6e+00     15  10122     8878  1.0e+00
theta[6]         6.1e+00  6.9e-02     6.8  -5.7e+00   6.4e+00     17   9765     8566  1.0e+00
theta[7]         1.1e+01  7.7e-02     6.8   8.4e-01   1.0e+01     23   7782     6826  1.0e+00
theta[8]         8.6e+00  1.0e-01     8.2  -3.9e+00   8.3e+00     22   6297     5523  1.0e+00
Samples were drawn using hmc with nuts.
For each parameter, N_Eff is a crude measure of effective sample size,
and R_hat is the potential scale reduction factor on split chains (at 
convergence, R_hat=1).
```
The `extract` method returns a struct or struct arrayfor parameters of interest
```
% return a struct with all parameters
la = fit.extract('permuted',true);  
mu = la.mu

% return an array with selected parameter
mu2 = fit.extract('pars','mu').mu;

% returns individual chains (each array element is a chain)
a = fit.extract('permuted',false);
```
Plotting traces is pretty basic at the moment
```
fit.traceplot;
```

###Example: rats
Failing on Stan 2.1.0, works on Stan 2.0.1
```
rats = importdata('rats.txt');
y = rats.data;
x = [8 15 22 29 36];
rats_dat = struct('N',size(y,1),'T',size(y,2),'x',x,'y',y,'xbar',mean(x));

rats_fit = stan('file','rats.stan','data',rats_dat,'verbose',true);
print(rats_fit);
```
which should look something like this:
```
>> print(fit);
Inference for Stan model: rats_model
4 chains: each with iter=(1000,1000,1000,1000); warmup=(0,0,0,0); thin=(1,1,1,1); 4000 iterations saved.
Warmup took (6.2, 1.5, 1.9, 1.6) seconds, 11 seconds total
Sampling took (0.26, 0.28, 0.29, 0.31) seconds, 1.1 seconds total
                Mean     MCSE  StdDev    5%   50%   95%  N_Eff  N_Eff/s    R_hat
lp__            -438  2.3e-01     6.8  -450  -438  -428    847      748  1.0e+00
accept_stat__   0.75  4.0e-03    0.21  0.33  0.80   1.0   2831     2500  1.0e+00
stepsize__      0.57  1.7e-02   0.024  0.54  0.57  0.61    2.0      1.8  5.2e+13
treedepth__      1.7  9.2e-02    0.44   1.0   2.0   2.0     23       20  1.0e+00
alpha[1]         240  4.1e-02     2.6   236   240   244   4000     3531  1.0e+00
alpha[2]         248  4.1e-02     2.6   244   248   252   4000     3531  1.0e+00
alpha[3]         252  4.2e-02     2.7   248   252   257   4000     3531  1.0e+00
alpha[4]         232  4.1e-02     2.6   228   232   237   4000     3531  1.0e+00
alpha[5]         232  4.3e-02     2.7   227   232   236   4000     3531  1.0e+00
alpha[6]         250  4.3e-02     2.7   245   250   254   4000     3531  1.0e+00
alpha[7]         229  4.2e-02     2.6   224   229   233   4000     3531  1.0e+00
alpha[8]         248  4.2e-02     2.6   244   248   253   4000     3531  1.0e+00
alpha[9]         283  4.3e-02     2.7   279   283   288   4000     3531  1.0e+00
alpha[10]        219  4.2e-02     2.6   215   219   224   4000     3531  1.0e+00
alpha[11]        258  4.3e-02     2.7   254   258   263   4000     3531  1.0e+00
alpha[12]        228  4.1e-02     2.6   224   228   232   4000     3531  1.0e+00
alpha[13]        242  4.2e-02     2.6   238   242   247   4000     3531  1.0e+00
alpha[14]        268  4.2e-02     2.7   264   268   273   4000     3531  1.0e+00
alpha[15]        243  4.1e-02     2.6   239   243   247   4000     3531  1.0e+00
alpha[16]        245  4.3e-02     2.7   241   245   250   4000     3531  1.0e+00
alpha[17]        232  4.3e-02     2.7   228   232   237   4000     3531  1.0e+00
alpha[18]        240  4.1e-02     2.6   236   240   245   4000     3531  1.0e+00
alpha[19]        254  4.2e-02     2.6   250   254   258   4000     3531  1.0e+00
alpha[20]        242  4.2e-02     2.7   237   242   246   4000     3531  1.0e+00
alpha[21]        249  4.2e-02     2.7   244   248   253   4000     3531  1.0e+00
alpha[22]        225  4.2e-02     2.7   221   225   230   4000     3531  1.0e+00
alpha[23]        229  4.1e-02     2.6   224   229   233   4000     3531  1.0e+00
alpha[24]        245  4.3e-02     2.7   241   245   250   4000     3531  1.0e+00
alpha[25]        234  4.3e-02     2.7   230   234   239   4000     3531  1.0e+00
alpha[26]        254  4.1e-02     2.6   250   254   258   4000     3531  1.0e+00
alpha[27]        254  4.2e-02     2.7   250   254   259   4000     3531  1.0e+00
alpha[28]        243  4.2e-02     2.7   239   243   247   4000     3531  1.0e+00
alpha[29]        218  4.3e-02     2.7   213   218   222   4000     3531  1.0e+00
alpha[30]        241  4.2e-02     2.6   237   241   246   4000     3531  1.0e+00
beta[1]          6.1  3.8e-03    0.24   5.7   6.1   6.5   4000     3531  1.0e+00
beta[2]          7.1  4.1e-03    0.26   6.6   7.1   7.5   4000     3531  1.0e+00
beta[3]          6.5  3.8e-03    0.24   6.1   6.5   6.9   4000     3531  1.0e+00
beta[4]          5.3  3.9e-03    0.25   4.9   5.3   5.7   4000     3531  1.0e+00
beta[5]          6.6  3.9e-03    0.25   6.2   6.6   7.0   4000     3531  1.0e+00
beta[6]          6.2  3.9e-03    0.24   5.8   6.2   6.6   4000     3531  1.0e+00
beta[7]          6.0  3.8e-03    0.24   5.6   6.0   6.4   4000     3531  1.0e+00
beta[8]          6.4  3.9e-03    0.25   6.0   6.4   6.8   4000     3531  1.0e+00
beta[9]          7.0  3.9e-03    0.25   6.6   7.0   7.5   4000     3531  1.0e+00
beta[10]         5.8  3.8e-03    0.24   5.5   5.8   6.2   4000     3531  1.0e+00
beta[11]         6.8  4.0e-03    0.25   6.4   6.8   7.2   4000     3531  1.0e+00
beta[12]         6.1  3.8e-03    0.24   5.7   6.1   6.5   4000     3531  1.0e+00
beta[13]         6.2  3.8e-03    0.24   5.8   6.2   6.6   4000     3531  1.0e+00
beta[14]         6.7  3.8e-03    0.24   6.3   6.7   7.1   4000     3531  1.0e+00
beta[15]         5.4  4.0e-03    0.25   5.0   5.4   5.8   4000     3531  1.0e+00
beta[16]         5.9  3.8e-03    0.24   5.5   5.9   6.3   4000     3531  1.0e+00
beta[17]         6.3  3.8e-03    0.24   5.9   6.3   6.7   4000     3531  1.0e+00
beta[18]         5.8  3.9e-03    0.25   5.4   5.8   6.3   4000     3531  1.0e+00
beta[19]         6.4  3.8e-03    0.24   6.0   6.4   6.8   4000     3531  1.0e+00
beta[20]         6.1  3.8e-03    0.24   5.7   6.1   6.4   4000     3531  1.0e+00
beta[21]         6.4  3.8e-03    0.24   6.0   6.4   6.8   4000     3531  1.0e+00
beta[22]         5.9  3.8e-03    0.24   5.5   5.9   6.2   4000     3531  1.0e+00
beta[23]         5.8  4.0e-03    0.25   5.3   5.8   6.2   4000     3531  1.0e+00
beta[24]         5.9  3.9e-03    0.25   5.5   5.9   6.3   4000     3531  1.0e+00
beta[25]         6.9  4.0e-03    0.25   6.5   6.9   7.3   4000     3531  1.0e+00
beta[26]         6.6  3.9e-03    0.24   6.1   6.5   7.0   4000     3531  1.0e+00
beta[27]         5.9  3.8e-03    0.24   5.5   5.9   6.3   4000     3531  1.0e+00
beta[28]         5.8  3.9e-03    0.25   5.4   5.8   6.2   4000     3531  1.0e+00
beta[29]         5.7  3.9e-03    0.25   5.3   5.7   6.1   4000     3531  1.0e+00
beta[30]         6.1  3.8e-03    0.24   5.7   6.1   6.5   4000     3531  1.0e+00
mu_alpha         242  4.3e-02     2.7   238   242   247   4000     3531  1.0e+00
mu_beta          6.2  2.0e-03    0.11   6.0   6.2   6.4   2990     2639  1.0e+00
sigmasq_y         37  1.4e-01     5.7    29    37    47   1594     1407  1.0e+00
sigmasq_alpha    217  9.8e-01      62   136   207   337   4000     3531  1.0e+00
sigmasq_beta    0.28  2.0e-03   0.097  0.14  0.26  0.46   2406     2124  1.0e+00
sigma_y          6.1  1.2e-02    0.46   5.4   6.1   6.9   1573     1389  1.0e+00
sigma_alpha       15  3.2e-02     2.0    12    14    18   4000     3531  1.0e+00
sigma_beta      0.52  1.9e-03   0.090  0.38  0.51  0.68   2155     1903  1.0e+00
alpha0           106  5.7e-02     3.6   100   106   112   4000     3531  1.0e+00
Samples were drawn using hmc with nuts.
For each parameter, N_Eff is a crude measure of effective sample size,
and R_hat is the potential scale reduction factor on split chains (at 
convergence, R_hat=1).
```
