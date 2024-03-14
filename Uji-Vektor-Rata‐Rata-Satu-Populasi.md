

$\[ T^2 = (\mathbf{X} - \boldsymbol{\mu}_0)^T (\mathbf{S})^{-1} (\mathbf{X} - \boldsymbol{\mu}_0) = n (\mathbf{X} - \boldsymbol{\mu}_0)^T \mathbf{S}^{-1} (\bar{\mathbf{X}} - \boldsymbol{\mu}_0) \]$

Statistik $\( T^2 \)$ ini disebut Hotelling's $\( T^2 \)$.

Jika jarak statistik yang diamati $\( T^2 \)$ terlalu besar, artinya jika
 $\( \hat{\mathbf{x}} \)$ terlalu jauh dari $\( \boldsymbol{\mu}_0 \)$, 
maka hipotesis $\( H_0: \boldsymbol{\mu} = \boldsymbol{\mu}_0 \)$ ditolak.

Jika $\( X_1, X_2, \ldots, X_n \)$ merupakan sampel acak dari populasi \( N_p(\mu, \Sigma) \), maka dengan \( \bar{X} = \frac{1}{n} \sum_{j=1}^{n} X_j \) dan \( S = \frac{1}{n-1} \sum_{j=1}^{n} (X_j - \bar{X})(X_j - \bar{X})^T \), maka \( \alpha = P \left( T^2 > \left( \frac{n}{n-1} \right) p F_{p,n-p}(\alpha) \right) = P \left( (\bar{X} - \mu)^T S^{-1} (\bar{X} - \mu) > \left( \frac{n}{n-1} \right) p F_{p,n-p}(\alpha) \right) \) di mana \( F_{p,n-p}(\alpha) \) adalah persentil atas ke-\( (100\alpha) \) dari distribusi \( F_{p,n-p} \).