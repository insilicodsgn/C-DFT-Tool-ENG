⚛️ C-DFT Reactivity Descriptors Calculation Tool

This tool is a simple web-based calculator designed to compute a molecule's reactivity properties (Ionization Energy, Chemical Potential, Chemical Hardness, etc.) using the Hückel/Koopmans approximation, based on the Density Functional Theory (DFT) approaches frequently used in quantum chemical calculations.

🌟 Features

* **HOMO and LUMO Energy Input:** Capability to perform calculations by entering the energy values of the molecule's Highest Occupied Molecular Orbital (HOMO) and Lowest Unoccupied Molecular Orbital (LUMO).
* **Unit Selection:** Ability to select the energy unit as Electronvolt (eV) or Hartree with automatic conversion.
* **Basic Reactivity Parameters:** Quickly calculates the molecule's fundamental reactivity descriptors.
* **Formulas Used:** The Koopmans approximation and C-DFT formulas used in the calculations are clearly specified.
* **Parameter Descriptions:** Short explanations of the chemical meaning of each calculated property (Chemical Potential, Hardness, etc.) are available.
* **Responsive Design:** Modern and clean interface suitable for use on mobile and desktop devices.

🛠️ How It Works?

This calculator estimates C-DFT (Conceptual Density Functional Theory) reactivity parameters based on Hückel and Koopmans theorems.

Inputs

Only two fundamental pieces of information are required for the tool to operate:

1.  $E_{\text{HOMO}}$: Highest Occupied Molecular Orbital Energy.
2.  $E_{\text{LUMO}}$: Lowest Unoccupied Molecular Orbital Energy.

Used Fundamental Formulas

Molecular reactivity properties are calculated using the Koopmans approximation as follows:

| Parameter | Formula | Description |
| :--- | :--- | :--- |
| Ionization Energy ($I$) | $$I \approx -E_{\text{HOMO}}$$ | Tendency to donate an electron. |
| Electron Affinity ($A$) | $$A \approx -E_{\text{LUMO}}$$ | Tendency to accept an electron. |
| Chemical Potential ($\mu$) | $$\mu = \frac{E_{\text{HOMO}} + E_{\text{LUMO}}}{2}$$ | Measure of electron transfer propensity. |
| Chemical Hardness ($\eta$) | $$\eta = \frac{E_{\text{LUMO}} - E_{\text{HOMO}}}{2}$$ | Resistance to change in the number of electrons. |
| Chemical Softness ($S$) | $$S = \frac{1}{\eta}$$ | Related to high reactivity. |
| Electronegativity ($\chi$) | $$\chi = -\mu$$ | Measure of the electron-attracting power. |
| Electrophilicity Index ($\omega$) | $$\omega = \frac{\mu^2}{2\eta}$$ | Measure of electrophilic power. |

> Note: All calculations are internally converted to the Electronvolt (eV) unit, and the results are presented in eV.

🚀 Getting Started

This tool is developed entirely with client-side **HTML, CSS, and JavaScript**, therefore it does not require any server or compilation steps.

1.  Download the `CDFT_ENG.html` file.
2.  Open the file in any modern web browser (Chrome, Firefox, Edge, etc.).
3.  Enter the required $E_{\text{HOMO}}$ and $E_{\text{LUMO}}$ values.
4.  Select the input unit (eV or Hartree).
5.  Click the "**Reaktivite Özelliklerini Hesapla**" (Calculate Reactivity Properties) button.

The results, along with descriptive titles and units, will be displayed instantly in eV.

---


👨‍💻 Developer: Emre Can Buluz (In Silico Design)
