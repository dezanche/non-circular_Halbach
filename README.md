# Non-circular Halbach Array Design using Conformal Mapping
This software illustrates how conformal mapping can be used to design Halbach magnet arrays on various shapes.

## Requirements
- Python 3.x
- install the packages listed in `requirements.txt` (e.g., `pip install -r requirements.txt`)

## Running the code
Run `non-circular_Halbach.py` from the command line (e.g., `> python non-circular_Halbach.py`) or inside an IDE like [Spyder](https://www.spyder-ide.org/).
When the dialog opens

![dialog](./images/dialog.png)

select the desired shape from the pull-down menu and hit OK to start the calculations. The _Use plotly_ option allows prettier viewing of the 3D arrangement of magnets but may not work on all systems.

## Output (rectangle shape chosen as example)
### Figure 1
3D rendering of magnet bars arranged around the rectangle cross section:
![Figure 1](./images/fig1.png)

### Figure 2
Section through the central plane of the arrangement in Fig. 1, showing _B_ field magnitude and field lines:
![Figure 2](./images/fig2.png)

### Figure 3
Left: location and orientation of the ideal dipole sources used in the 2D calculations. Right: _B_ field lines from the 2D calculation.
![Figure 3](./images/fig3.png)

### Figure 4
_B_ field magnitude (color scale) and direction (white arrows). The grey contour is the original outline (rectangle) scaled by a factor of 0.8. The white outline is the shape defined by the white dots (local field minima) scaled by a factor of 0.9.
![Figure 4](./images/fig4.png)

## Licenses
This repository is free software: you can redistribute it and/or modify it under the terms of the [GNU General Public License](https://www.gnu.org/licenses/gpl-3.0.en.html) as published by the Free Software Foundation, either version 3 of the License, or any later version.\
This software is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the [GNU General Public License](https://www.gnu.org/licenses/gpl-3.0.en.html) for more details.

![CClicense](https://i.creativecommons.org/l/by-nd/4.0/88x31.png)\
All other original content in this repository (including this README file) is licensed under a [Creative Commons Attribution-NoDerivatives 4.0 International License](https://creativecommons.org/licenses/by-nd/4.0/).
