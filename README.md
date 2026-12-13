# Filters & Resonance — Interactive Electrical Engineering Lab

A classroom-first introduction to passive analog filters, from RC and RL circuits to series RLC resonance, Butterworth and Chebyshev Type-I responses.

**Open `index.html` in a browser** for the interactive lecture: no installation, Python, internet, or external libraries are required. Change components, select the filter, and explore the response. On GitHub, the static diagrams and explanations below are readable directly. To host the interactive page, enable GitHub Pages (Settings → Pages → Deploy from a branch → main → /root).

## 1. Impedance and voltage division

For ideal components, with zero source impedance and no output loading:

$$Z_R=R,\qquad Z_L=j\omega L,\qquad Z_C=\frac{1}{j\omega C}$$

$$\omega=2\pi f,\qquad H(j\omega)=\frac{V_{out}}{V_{in}}=\frac{Z_{out}}{Z_{total}}$$

At low frequencies C approaches an open circuit and L a short circuit; at high frequencies the reverse occurs. A −3.0103 dB cutoff corresponds to a gain of $1/\sqrt{2}$ of the reference magnitude.

## 2. RC filters

### 2.1 Low-pass — output across C

![RC LPF circuit](assets/rc-lpf-ckt.svg)

$$H(j\omega)=\frac{1}{1+j\omega RC},\qquad |H|=\frac{1}{\sqrt{1+(\omega RC)^2}}$$

At low frequencies the capacitor dominates the impedance, so its voltage approaches the input. At high frequencies its voltage approaches zero.

$$f_c=\frac{1}{2\pi RC}$$

![RC LPF response](assets/rc-lpf-plot.svg)

### 2.2 High-pass — output across R

![RC HPF circuit](assets/rc-hpf-ckt.svg)

$$H(j\omega)=\frac{j\omega RC}{1+j\omega RC},\qquad |H|=\frac{\omega RC}{\sqrt{1+(\omega RC)^2}}$$

Low frequencies produce little current; high frequencies produce nearly $V_{in}/R$. Hence $V_R$ approaches the input at high frequency.

$$f_c=\frac{1}{2\pi RC}$$

![RC HPF response](assets/rc-hpf-plot.svg)

### 2.3 Band-pass — buffered HPF followed by LPF

![RC BPF circuit](assets/rc-bpf-ckt.svg)

The buffer prevents loading between stages. The stage corners are

$$f_a=\frac{1}{2\pi R_1C_1},\qquad f_b=\frac{1}{2\pi R_2C_2}$$

Choose $f_a<f_b$ for a useful passband. With $\omega_a=2\pi f_a$, $\omega_b=2\pi f_b$:

$$H(j\omega)=\frac{j\omega}{j\omega+\omega_a}\frac{\omega_b}{j\omega+\omega_b}$$

The exact combined half-power frequencies, measured relative to the peak, are

$$f_{L,H}=\frac{\sqrt{(f_a+f_b)^2+4f_af_b}\mp(f_a+f_b)}{2}$$

$$f_0=\sqrt{f_af_b},\quad BW=f_a+f_b,\quad |H|_{peak}=\frac{f_b}{f_a+f_b}$$

The stage corners approximate the actual cutoffs only when sufficiently separated. For R1=10 kΩ, C1=1 μF, R2=1 kΩ, C2=0.1 μF, the exact cutoffs are about 15.61 Hz and 1623.1 Hz.

![RC BPF response](assets/rc-bpf-plot.svg)

## 3. RL filters

### 3.1 Low-pass — output across R

![RL LPF circuit](assets/rl-lpf-ckt.svg)

$$H(j\omega)=\frac{R}{R+j\omega L},\qquad |H|=\frac{R}{\sqrt{R^2+(\omega L)^2}}$$

At low frequency L is almost a short; at high frequency L restricts current and the voltage across R decreases.

$$f_c=\frac{R}{2\pi L}$$

![RL LPF response](assets/rl-lpf-plot.svg)

### 3.2 High-pass — output across L

![RL HPF circuit](assets/rl-hpf-ckt.svg)

$$H(j\omega)=\frac{j\omega L}{R+j\omega L},\qquad |H|=\frac{\omega L}{\sqrt{R^2+(\omega L)^2}}$$

At high frequencies the inductor dominates total impedance, so its voltage approaches the input.

$$f_c=\frac{R}{2\pi L}$$

![RL HPF response](assets/rl-hpf-plot.svg)

### 3.3 Band-pass — buffered HPF followed by LPF

![RL BPF circuit](assets/rl-bpf-ckt.svg)

$$f_a=\frac{R_1}{2\pi L_1},\qquad f_b=\frac{R_2}{2\pi L_2}$$

$$H(j\omega)=\frac{j\omega L_1}{R_1+j\omega L_1}\frac{R_2}{R_2+j\omega L_2}$$

Use the same exact two-cutoff, peak and bandwidth equations as the buffered RC band-pass. For R1=10 Ω, R2=100 Ω and L1=L2=10 mH, the combined cutoffs are approximately 134.37 Hz and 1885.1 Hz.

![RL BPF response](assets/rl-bpf-plot.svg)

## 4. Series RLC filters

$$Z=R+j\left(\omega L-\frac{1}{\omega C}\right),\qquad D=1-\omega^2LC+j\omega RC$$

$$f_0=\frac{1}{2\pi\sqrt{LC}},\quad Q=\frac{1}{R}\sqrt{\frac{L}{C}},\quad A=\frac{1}{Q^2}-2$$

### 4.1 Low-pass — output across C

![RLC LPF circuit](assets/rlc-lpf-ckt.svg)

$$H_C=\frac1D,\qquad |H_C|=\frac{1}{\sqrt{(1-\omega^2LC)^2+(\omega RC)^2}}$$

$$f_c=f_0\sqrt{\frac{\sqrt{A^2+4}-A}{2}}$$

At low frequency, almost the entire voltage appears across C despite the small current. At high frequency, both current and capacitive reactance are small. The cutoff is relative to unity DC gain; with resonant peaking it is not relative to the peak.

![RLC LPF response](assets/rlc-lpf-plot.svg)

### 4.2 High-pass — output across L

![RLC HPF circuit](assets/rlc-hpf-ckt.svg)

$$H_L=\frac{-\omega^2LC}{D},\qquad |H_L|=\frac{\omega^2LC}{\sqrt{(1-\omega^2LC)^2+(\omega RC)^2}}$$

$$f_c=f_0\sqrt{\frac{\sqrt{A^2+4}+A}{2}}$$

At high frequency the inductor dominates the impedance; at low frequency it has little voltage. Cutoff uses unity high-frequency gain as reference.

![RLC HPF response](assets/rlc-hpf-plot.svg)

### 4.3 Band-pass — output across R

![RLC BPF circuit](assets/rlc-bpf-ckt.svg)

$$H_R=\frac{j\omega RC}{D},\qquad |H_R|=\frac{R}{\sqrt{R^2+(\omega L-1/(\omega C))^2}}$$

At resonance, the current and resistor voltage are maximum. At either cutoff the magnitude of net reactance equals R.

$$f_{L,H}=\frac{\sqrt{R^2+4L/C}\mp R}{4\pi L},\qquad BW=\frac{R}{2\pi L},\qquad Q=\frac{f_0}{BW}$$

![RLC BPF response](assets/rlc-bpf-plot.svg)

Taking the output across the combined LC section instead yields a band-stop response, with the same two half-power frequencies.

## 5. What actually happens during resonance?

All three elements carry the same current. Their RMS voltage magnitudes are $V_R=IR$, $V_L=IX_L$, $V_C=IX_C$.

| Frequency | Dominant reactance | Current | Output that dominates |
|---|---|---|---|
| Very low | C | Small | VC ≈ Vin |
| Resonance | XL = XC | Maximum | VR = Vin; VL and VC cancel in KVL |
| Very high | L | Small | VL ≈ Vin |

![Reactance and impedance](assets/reactplot.svg)

At resonance $Z=R$, $I=V_{in}/R$. With R=20 Ω, L=10 mH, C=1 μF and Vin=10 V RMS, f0=1591.55 Hz, I=0.5 A and VL=VC=50 V RMS. The two reactive voltages are 180° apart, so they cancel in the voltage sum.

![Voltage phasors at resonance](assets/phasor.svg)

### Energy and instantaneous power

$$E_L=\tfrac12 Li^2,\qquad E_C=\tfrac12 Cv_C^2$$

For $i=I_m\sin\theta$ (with $\theta=\omega t$):

$$p_L=\frac{I_m^2 X_L}{2}\sin 2\theta,\quad p_C=-\frac{I_m^2 X_C}{2}\sin 2\theta,\quad p_R=I_m^2R\sin^2\theta$$

At resonance $p_L=-p_C$ at every instant. When C releases energy, L absorbs exactly that amount, and vice versa. Their total stored energy is constant in ideal sinusoidal steady state. The source supplies only resistor loss, $p_{source}=p_R\ge0$. Away from resonance, their powers do not cancel and energy can return to the source during part of a cycle. Startup is not steady state.

![Instantaneous power at resonance](assets/powerplot.svg)

| Ideal series RLC | Ideal parallel RLC with parallel R |
|---|---|
| Minimum input impedance at resonance | Maximum input impedance at resonance |
| Maximum supply current at fixed voltage | Minimum supply current at fixed voltage |
| Unity power factor | Unity power factor |

## 6. Butterworth and Chebyshev Type I

Start from the RLC LPF with $x=f/f_0$:

$$|H|=\frac{1}{\sqrt{1+(1/Q^2-2)x^2+x^4}}$$

### Butterworth: maximally flat

Eliminate the $x^2$ term by setting $Q=1/\sqrt{2}$:

$$R=\sqrt{2L/C},\qquad f_c=f_0$$

General order n:

$$|H_B|=\frac{1}{\sqrt{1+(f/f_c)^{2n}}}$$

### Chebyshev: allow ripple for selectivity

$$|H_{Ch}|=\frac{1}{\sqrt{1+\epsilon^2T_n^2(f/f_p)}},\quad \epsilon=\sqrt{10^{A_p/10}-1}$$

For n=2, $T_2(x)=2x^2-1$. The required Q for a second-order Chebyshev shape is

$$Q=\left(2-\frac{2\epsilon}{\sqrt{1+\epsilon^2}}\right)^{-1/2}$$

With L=10 mH, C=1 μF: Butterworth requires R≈141.42 Ω; 1 dB Chebyshev requires R≈104.55 Ω; 3 dB Chebyshev requires R≈76.63 Ω. A unity-DC-gain passive RLC realizes the same response shape after gain normalization and frequency scaling. Natural frequency is not generally the Chebyshev passband edge.

![Butterworth vs Chebyshev](assets/designplot.svg)

The comparison uses equal numerical edge frequencies, with each response normalized to its peak. The Butterworth edge is its −3 dB frequency, while the Chebyshev edge is its specified ripple boundary. The same-order filters have the same asymptotic roll-off (−20n dB/decade for LPF), but the transition behavior differs.

| Property | Butterworth | Chebyshev Type I |
|---|---|---|
| Passband | Maximally flat | Equiripple |
| Transition | More gradual | Sharper for comparable specifications |
| Order n LPF asymptotic slope | −20n dB/dec | −20n dB/dec |

**Conclusion:** LPF/HPF/BPF tell us which frequencies to pass; RC/RL/RLC tell us how the circuit is implemented; Butterworth/Chebyshev tell us the desired response shape.

## 7. Suggested 60-minute lesson

| Time | Activity |
|---|---|
| 0–5 min | Impedance and voltage divider |
| 5–18 min | RC and RL LPF, HPF, BPF |
| 18–30 min | Series RLC output selection and cutoff calculations |
| 30–45 min | Resonance, phasors, instantaneous power and energy |
| 45–55 min | Butterworth and Chebyshev, varying Q and order |
| 55–60 min | Classroom questions in interactive lesson |

## Files

- `index.html` — standalone interactive lecture; responsive SVG plots and component controls.
- `README.md` — static lecture notes and mathematical reference.
- `assets/` — original circuit diagrams and frequency/power responses used in these notes.

All calculations are ideal linear lumped-element models, not a substitute for hardware safety or measured performance. In particular, resonant component voltages can exceed the input and must stay within component ratings.
