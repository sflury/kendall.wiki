<!DOCTYPE html>

<html lang="en" data-content_root="./">

<section id="module-OutLines">
<span id="outlines-module"></span><h1>OutLines module</h1>

<h3>phi_out</h3>
<dl class="py function">
<dt class="sig sig-object py" id="OutLines.phi_out">
<span class="sig-prename descclassname"><span class="pre">OutLines.</span></span><span class="sig-name descname"><span class="pre">phi_out</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">w</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">w0</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">vinf</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">alpha</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">beta</span></span></em><span class="sig-paren">)</span></dt>
<dd><dl class="simple">
<dt>Name:</dt><dd><p>phi_out</p>
</dd>
<dt>Purpose:</dt><dd><p>Calculate the nebular emission line profile for a galactic outflow
assuming a power-law density field, a beta-law velocity field,
and the Sobolev approximation.</p>
</dd>
<dt>Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">wave (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>array of observed wavelengths</p>
</dd>
<dt class="field-even">wave0 (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>rest-frame central wavelength</p>
</dd>
<dt class="field-odd">vinf (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>terminal velocity in c units</p>
</dd>
<dt class="field-even">alpha (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>power-law index of density field</p>
</dd>
<dt class="field-odd">beta (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>power-law index of velocity field</p>
</dd>
</dl>
</dd>
<dt>Returns:</dt><dd><p>:phi (<em>np.ndarray</em>) : emission line profile in units of wavelength^(-1)</p>
</dd>
</dl>
</dd></dl>

<h3>tau_out</h3>
<dl class="py function">
<dt class="sig sig-object py" id="OutLines.tau_out">
<span class="sig-prename descclassname"><span class="pre">OutLines.</span></span><span class="sig-name descname"><span class="pre">tau_out</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">wave</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">wave0</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">vinf</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">alpha</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">beta</span></span></em><span class="sig-paren">)</span></dt>
<dd><dl class="simple">
<dt>Name:</dt><dd><p>tau_out</p>
</dd>
<dt>Purpose:</dt><dd><p>Calculate the absorption line profile for a galactic outflow
assuming a power-law density field, a beta-law velocity field,
and the Sobolev approximation.</p>
</dd>
<dt>Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">wave (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>array of observed wavelengths</p>
</dd>
<dt class="field-even">wave0 (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>rest-frame central wavelength</p>
</dd>
<dt class="field-odd">vinf (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>terminal velocity in c units</p>
</dd>
<dt class="field-even">alpha (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>power-law index of density field</p>
</dd>
<dt class="field-odd">beta (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>power-law index of velocity field</p>
</dd>
</dl>
</dd>
<dt>Returns:</dt><dd><p>:tau (<em>np.ndarray</em>) : unitless absorption line profile</p>
</dd>
</dl>
</dd></dl>

</section>

  </body>
</html>