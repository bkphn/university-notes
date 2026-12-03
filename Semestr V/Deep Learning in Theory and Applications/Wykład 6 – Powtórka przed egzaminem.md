[]

$\mathbf{x}=\begin{bmatrix}x^{(t)} \\ x^{(t-1)} \\ x^{(t-2)} \\ x^{(t-3)} \\ x^{(t-4)} \end{bmatrix}$


## Feedforward

Conv Layer:

$$\mathbf{z}^{(t)}=\mathrm{ReLU}(\mathbf{x}\ast\mathbf{w})=\mathrm{ReLU}\begin{bmatrix} 
x^{(t)}w_{1}+x^{(t-1)}w_{2}+x^{(t-2)}w_{3} \\
x^{(t-1)}w_{1}+x^{(t-2)}w_{2}+x^{(t-3)}w_{3} \\
x^{(t-2)}w_{1}+x^{(t-3)}w_{2}+x^{(t-4)}w_{3} \\
\end{bmatrix}$$
Rec Layer

$$\mathbf{h}^{(t)}=\Psi(\mathbf{z}^{(t)}\mathbf{v}_{1}+\mathbf{h}^{(t-1)}\mathbf{v}_{r})$$

$$\mathbf{h}^{(t-1)}=\Psi(\mathbf{z}^{(t-1)}\mathbf{v}_{1}+\mathbf{h}^{(t-2)}\mathbf{v}_{r})$$

$$\mathbf{h}^{(t-2)}=\Psi(\mathbf{z}^{(t-2)}\mathbf{v}_{1}+\mathbf{h}^{(t-3)}\mathbf{v}_{r})$$

Output Layer


$$\hat{y}^{(t)}=\Phi(\mathbf{h}^{(t)}\mathbf{u}_{1}+\mathbf{z}^{(t)}\mathbf{u}_{2}+b)$$

---

## Backpropagation Through Time

$$\mathcal{L}=\frac{1}{T}\sum_{t=1}^T (y^{(t)}-\hat{y}^{(t)})^2$$

$T$ to liczba wszystkich czasowym pomiarów

---

## Output Layer

$$\boxed{\frac{\partial{ \mathcal{L} }}{\partial{  \mathbf{u}_{1} }}=\frac{\partial{ \mathcal{L} }}{\partial{  \hat{y} }}\cdot \frac{\partial{ \hat{y} }}{\partial{ \mathbf{u}_{1} }}}$$

$$\frac{\partial{ \mathcal{L} }}{\partial{\hat{y}  }}=\frac{2}{T} \sum_{t=1}^T (y^{(t)}-\hat{y}^{(t)})(-1)$$

$$\frac{\partial{ \hat{y} }}{\partial{ \mathbf{u}_{1} }}=\Phi'(\mathbf{u}_{1}\mathbf{h}^{(t)}+\mathbf{u}_{2}\mathbf{z}^{(t)}+b)\cdot \mathbf{h}^{(t)}$$

$$\boxed{\mathbf{u}_{1}\leftarrow \mathbf{u}_{1}-\eta \frac{\partial{ \mathcal{L} }}{\partial{ \mathbf{u}_{1}  }} }$$

---

$$\boxed{\frac{\partial{ \mathcal{L} }}{\partial{ \mathbf{u}_{2} }}=\frac{\partial{ \mathcal{L} }}{\partial{ \hat{y} }}\cdot \frac{\partial{ \hat{y} }}{\partial{ \mathbf{u}_{2}  }}}$$

$$\frac{\partial{ \hat{y} }}{\partial{ \mathbf{u}_{2}}}=\Phi'(\mathbf{u}_{1}\mathbf{h}^{(t)}+\mathbf{u}_{2}\mathbf{z}^{(t)}+b)\cdot \mathbf{z}^{(5)}$$

$$\boxed{\mathbf{u}_{2}\leftarrow \mathbf{u}_{2}-\eta \frac{\partial{ \mathcal{L} }}{\partial{ \mathbf{u}_{2}  }}}$$

---

$$\boxed{\frac{\partial{ \mathcal{L} }}{\partial{ b }}=\frac{\partial{ \mathcal{L} }}{\partial{ \hat{y} }}\cdot \frac{\partial{ \mathcal{L} }}{\partial{ b }}}$$

$$\frac{\partial{ \mathcal{L} }}{\partial{ b }}=\Phi'(\mathbf{u}_{1}\mathbf{h}^{(t)}+\mathbf{u}_{2}\mathbf{z}^{(t)}+b)$$

$$\boxed{b\leftarrow b-\eta\frac{\partial{ \mathcal{L} }}{\partial{ b  }}}$$

--- 

## Rec Layer


$$\boxed{\frac{\partial{ \mathcal{L} }}{\partial{ \mathbf{v}_{1} }}=\frac{\partial{ \mathcal{L} }}{\partial{ \hat{y} }}\cdot \frac{\partial{ \hat{y} }}{\partial{\mathbf{h}^{(t)}  }}\left( \frac{\partial{ \mathbf{h}^{(t)} }}{\partial{ \mathbf{v}_{1}  }} + \frac{\partial{ \mathbf{h}^{(t)} }}{\partial{ \mathbf{h}^{(t-1)}  }}\left( \frac{\partial{ \mathbf{h}^{(t-1)} }}{\partial{ \mathbf{v}_{1} }}+\frac{\partial{ \mathbf{h}^{(t-1)} }}{\partial{  \mathbf{h}^{(t-2)} }}\left( \frac{\partial{ \mathbf{h}^{(t-2)} }}{\partial{ \mathbf{v}_{1}  }} \right) \right)\right)}$$

Let $\Phi'(\cdot)\vert_{i}=\Phi'(\mathbf{u}_{1}\mathbf{h}^{(i)}+\mathbf{u}_{2}\mathbf{z}^{(i)}+b)$ and $\Psi'(\cdot)\bigg\vert_{i}=\Psi'(\mathbf{v}_{1}\mathbf{z}^{(t)}+\mathbf{v}_{r}\mathbf{h}^{(t-1)})$.

$$\frac{\partial{ \hat{y} }}{\partial{ \mathbf{h}^{(t)}}}=\Phi'(\cdot)\bigg\vert_{t}\cdot \mathbf{u}_{1}$$

$$\frac{\partial{ \mathbf{h}^{(t)} }}{\partial{ \mathbf{h}^{(t-1)}}}=\Psi'(\cdot)\bigg\vert_{t}\cdot \mathbf{v}_{r}$$

$$\frac{\partial{ \mathbf{h}^{(t-1)} }}{\partial{ \mathbf{h}^{(t-2)} }}=\Psi'(\cdot)\bigg\vert_{t-1}\cdot \mathbf{v}_{r}$$

$$\frac{\partial{  \mathbf{h}^{(t)}}}{\partial{ \mathbf{v}_{1}}}=\Psi'(\cdot)\bigg\vert_{t}\mathbf{z}^{(t)}$$

$$\frac{\partial{ \mathbf{h}^{(t-1)} }}{\partial{ \mathbf{v}_{1}}}=\Psi'(\cdot)\bigg\vert_{t-1}\cdot \mathbf{z}^{(t-1)}$$

$$\frac{\partial{ \mathbf{h}^{(t-2)} }}{\partial{ \mathbf{v}_{1}  }}=\Psi'(\cdot)\bigg\vert_{t-2}\cdot \mathbf{z}^{(t-2)}$$

$$\boxed{\mathbf{v}_{1}\leftarrow \mathbf{v}_{1}-\eta \frac{\partial{ \mathcal{L} }}{\partial{ \mathbf{v}_{1} }}}$$