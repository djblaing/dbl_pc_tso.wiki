# List of Models

---

## 1. First order Fourier series fit

### A) Fixed period P_roestel

f(t) = a₀ + a₁ cos(2πt / P_roestel) + b₁ sin(2πt / P_roestel)

### B) Fit for P as a free parameter

f(t) = a₀ + a₁ cos(2πt / P) + b₁ sin(2πt / P)

---

## 2. Second order Fourier series fit

### C) Fixed period P_roestel

f(t) = a₀ + a₁ cos(2πt / P_roestel) + b₁ sin(2πt / P_roestel)
     + a₂ cos(4πt / P_roestel) + b₂ sin(4πt / P_roestel)

### D) Fit for P as a free parameter

f(t) = a₀ + a₁ cos(2πt / P) + b₁ sin(2πt / P)
     + a₂ cos(4πt / P) + b₂ sin(4πt / P)

### E) Fit for P₁ and P₂ separately as free parameters

f(t) = a₀ + a₁ cos(2πt / P₁) + b₁ sin(2πt / P₁)
     + a₂ cos(4πt / P₂) + b₂ sin(4πt / P₂)

---

## 3. Fourth harmonic Fourier series fit

(skip n=3 due to symmetry of light curve)

### F) Fixed period P_roestel

f(t) = a₀ + a₁ cos(2πt / P_roestel) + b₁ sin(2πt / P_roestel)
     + a₂ cos(4πt / P_roestel) + b₂ sin(4πt / P_roestel)
     + a₄ cos(8πt / P_roestel) + b₄ sin(8πt / P_roestel)

### G) Fit for P as a free parameter

f(t) = a₀ + a₁ cos(2πt / P) + b₁ sin(2πt / P)
     + a₂ cos(4πt / P) + b₂ sin(4πt / P)
     + a₄ cos(8πt / P) + b₄ sin(8πt / P)

### H) Fit for P₁, P₂, and P₄ separately as free parameters

f(t) = a₀ + a₁ cos(2πt / P₁) + b₁ sin(2πt / P₁)
     + a₂ cos(4πt / P₂) + b₂ sin(4πt / P₂)
     + a₄ cos(8πt / P₄) + b₄ sin(8πt / P₄)