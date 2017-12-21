This python3 based code is written to process [PEARL neutron powder diffractometer](https://pearl.tudelft.nl) data (yourself). Reading the data is done with
`a=pearl.data('P1751006.txt')`
which makes 'a' a 'pearl.data' class and plots the diffractogram in counts/seconds vs 2theta scattering angle.

The functions inside the class enable some 'easy' or 'easier' ways to play with the data, without needing to do too much scripting.

Currently:

`    def set_xrange(self, *args)`

`    def correct_pixels(self, pixels)`

`    def calc_Q_d(self)`

`    def group_intensities(self, *args, **kwargs)`

`    def __sub__(self,other)`

`    def __add__(self,other)`

`    def __mul__(self,other)`

`    def plot(self, label=None, marker=None, markersize=None, cps=None, corr=None, color=None, x=None, 
par=None, yspread=False, contour=False, group=None)`

`    def scale_to(self, other)`

`    def fit_gaussianBKG(self, tth_min=11, tth_max=158)`

`    def findpeaks(self)`

`    def toggleerrorbar(self)`

`    def x2ticksBanks(self)`

`    def x2ticksFCC(self, lattice_spacing, wavelength=lambda_533)`

`    def x2ticksBCC(self, lattice_spacing, wavelength=lambda_533)`

`    def write_PearlFile(self,*args, **kwargs)`

`    def write_GsasFile(self,*args,**kwargs)`

`    def write_FullProfFile(self,*args, **kwargs)`

`    def write_XYfile(self,*args, **kwargs)`

`    def write_dYfile(self,*args, **kwargs)`

`    def write_QYfile(self,*args, **kwargs)`

`    def write_XYEfile(self,*args, **kwargs)`

`    def write_dYEfile(self,*args, **kwargs)`

`    def write_QYEfile(self,*args, **kwargs)`


