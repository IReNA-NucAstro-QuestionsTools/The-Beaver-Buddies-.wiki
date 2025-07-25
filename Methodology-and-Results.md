#Steps and Results

As previously mentioned, we will adopt the Brazilian Nuclear Potential (BNP) to describe the nuclear interaction. Since we are dealing with an optical potential—which includes both a real part, representing the nuclear interaction between the colliding nuclei, and an imaginary part, accounting for the absorption of flux from the elastic scattering channel—we assume that the optical potential can be written as follows:

$$
U_{op} = N_R V_N^{BNP} + N_i V_N^{BNP}
$$

Hence, we assume that the imaginary part of the potential is proportional to its real part. It is important to note that two free parameters are introduced in this approach: $N_R$ and $N_i$. The parameter $N_R$ scales the strength of the real (nuclear) part of the potential, while $N_i$ governs the strength of the imaginary part, which accounts for the absorption of flux from the elastic channel.

The first stage of our analysis consists in investigating the phase shifts for the $^{12}\text{C}+\alpha$ reaction (considering only the first excited state of $^{12}C$), as they are directly related to the resonant behavior observed in the astrophysical S-factor. This connection can be understood through the following expression:

$$
\delta_J \approx arctan(\frac{\Gamma/2}{E_R-E})
$$

Hence, for each partial wave—of which only the first few contribute significantly at astrophysical energies—when the system's energy approaches that of a resonance, the corresponding term in the cross section tends to diverge. This behavior manifests as a sharp increase (a "bump") of approximately $\pi$ in the phase shift. Physically, such resonant behavior reflects the formation of a quasi-bound state in the compound nucleus $^{16}$O, which can be interpreted as a configuration of an $\alpha$ particle interacting with a $^{12}$C core.


Following this first stage, we developed a Python program which runs **FRESCO** to fit the phase shifts for each value of the total angular momentum $J$ by varying the normalization factor $N_R$. As pointed out in the reference work, this procedure introduces a $J$-dependent character into the nuclear potential. The best-fit phase shifts obtained for each partial wave are presented below. Additionally, we include the corresponding $\chi^2$ curves as a function of $N_R$ for $J = 0$, $1$, and $3$, to illustrate how the fitting procedure was performed and to provide insight into the sensitivity of the fit to the choice of $N_R$.

<p align="center">
  <img src="https://github.com/user-attachments/assets/955e5921-9676-4ab6-b563-c336ac1696b4" alt="Ps" width="45%">
  <img src="https://github.com/user-attachments/assets/ee094cd4-766e-4510-882b-b1ee8f18053c" alt="Ps2" width="45%">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/a97c9690-1510-43ce-91fc-8cef0b0d29d6" alt="J1" width="45%">
  <img src="https://github.com/user-attachments/assets/97b6a8fd-c3ab-49e6-abfe-a5dc7c6f3f72" alt="J0" width="45%">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/f10cc845-cab8-45a1-8386-3b65442cb9fb" alt="J3" width="45%">
</p>

The best-fit values obtained for each J are presented in the table below

| J | Best-fit $N_R$ | 
|---|----------------|
| 0 | 0.8895           |
| 1 | 0.9698           |      
| 2 | 0.9491           |      
| 3 | 0.9774           |      
| 4 | 0.9023           |      
| 5 | 0.9997           |      


With the best-fit values of $N_R$ determined for each $J$, we can now proceed to calculate the fusion cross section by turning on the imaginary part of the optical potential. The goal at this stage is to reproduce the resonant behavior observed in the experimental data. To achieve this, we adjust the normalization factor $N_i$ for each $J$, as this parameter controls both the width and the height of the resonance associated with that specific partial wave.

Since we are working in the low-energy regime relevant for astrophysics, the imaginary part of the potential is expected to be small. This is indeed what we find: we are able to describe the resonant features with values of $N_i$ on the order of $10^{-10}$ for all $J$.

It is also important to note that while the reaction code FRESCO provides the fusion cross section contribution for each $J$, we used an external Fortran program to convert these outputs into physical cross sections, following the relation given below:

$$
S(E) = \sigma(E) E e^{2\pi\eta}
$$

In the figure below, the bottom panel shows the individual contributions of each $J$ to the astrophysical S-factor, while the top panel presents the total S-factor resulting from the sum of all partial waves. A good agreement with the experimental data can be clearly observed, particularly in the resonant regions

<p align="center">
  <img src="https://github.com/user-attachments/assets/2f521e19-2cbb-4bb8-9ac7-452bf57b0bc0" alt="S-factor" width="65%">
</p>

The next step was to include an additional state of $^{12}$C — specifically the excited $0^+$ state at 7.654 MeV — in the coupled-channel calculations. The goal was to investigate how the inclusion of inelastic excitations affects the fusion cross section and, consequently, the astrophysical S-factor. In other words, we aim to understand whether, and to what extent, the coupling to this inelastic state influences the fusion process.

We performed the Coupled-Channel Calculation coupling also the Hoyle-State (state above) for each J with the same parameters obtained throught the previous analysis to verify the effects mentioned , in the figure below we show this effect, confirming that coupling more inelastic states do a strong difference in the fusion cross-section, what was our main goal. 


Building upon the previous coupled-channel calculation, in which one inelastic state of $^{12}$C was already included, we extended the model by also coupling the Hoyle state ($0^+$ at 7.654 MeV) for each value of $J$. Using the same parameters obtained from the earlier analysis, our goal was to evaluate whether the inclusion of an additional inelastic state would further impact the fusion cross section and the astrophysical S-factor. As shown in the figure below, the effect is indeed significant—demonstrating that coupling multiple inelastic states leads to notable modifications in the fusion behavior. This result reinforces the importance of channel couplings in low-energy nuclear reactions.


<p align="center">
  <img src="https://github.com/user-attachments/assets/a7afc5c8-f248-4a2f-98c0-3832ce6dfb98" alt="S-factor State Comparison" width="65%">
</p>

The next step was to repeat the procedure described earlier, this time aiming to fit the resonant structures observed in the experimental astrophysical S-factor data. In this context, the normalization factors $N_R$ were once again varied for each value of $J$ in order to achieve the best agreement. The resulting $N_R$ values obtained for each partial wave are presented below

| J | Best-fit $N_R$ | 
|---|----------------|
| 0 | 0.9688           |
| 1 | 1.0809           |      
| 2 | 0.9228           |      
| 3 | 1.0687           |      
| 4 | 0.9676           |      
| 5 | 0.9720           |  

The order of magnitude of the $N_i$ parameter used in this case was the same as in the previous analysis. The results obtained from the coupled-channel calculations are presented in the figure below

<p align="center">
  <img src="https://github.com/user-attachments/assets/763e4bc3-49f2-443a-960c-40d4a480a03e" alt="S-factor 2" width="65%">
</p>

It is clear that the inclusion of the Hoyle state in the coupling scheme allows us to access additional resonances that were not present in the previous case and are in the experimental data. This highlights the significant role of inelastic channels in the fusion process. However, some fine-tuning of the parameters is still required in order to fully reproduce the detailed resonant structure observed in the experimental data, that is the reason we did not show the sum of the contributions.

Our plan is to include additional inelastic channels, particularly higher-lying excited states, in order to investigate whether their coupling continues to influence the fusion cross section. The goal is to determine up to which excitation energy the inelastic couplings have a significant effect on the fusion process.

