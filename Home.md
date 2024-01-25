<!DOCTYPE html>

<html lang="en" data-content_root="./">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" /><meta name="generator" content="Docutils 0.19: https://docutils.sourceforge.io/" />

    <title>kendall module &#8212; kendall-main  documentation</title>
    <link rel="stylesheet" type="text/css" href="_static/pygments.css?v=b3523f8e" />
    <link rel="stylesheet" type="text/css" href="_static/alabaster.css?v=039e1c02" />
    <script src="_static/documentation_options.js?v=5929fcd5"></script>
    <script src="_static/doctools.js?v=888ff710"></script>
    <script src="_static/sphinx_highlight.js?v=dc90522c"></script>
    <link rel="index" title="Index" href="genindex.html" />
    <link rel="search" title="Search" href="search.html" />
    <link rel="prev" title="Welcome to kendall-main’s documentation!" href="index.html" />
   
  <link rel="stylesheet" href="_static/custom.css" type="text/css" />
  
  
  <meta name="viewport" content="width=device-width, initial-scale=0.9, maximum-scale=0.9" />

  </head><body>
            
  <section id="module-kendall">
<span id="kendall-module"></span><h1>kendall module<a class="headerlink" href="#module-kendall" title="Link to this heading">¶</a></h1>

<h3>kendall</h3>
<dl class="py function">
<dt class="sig sig-object py" id="kendall.kendall">
<span class="sig-prename descclassname"><span class="pre">kendall.</span></span><span class="sig-name descname"><span class="pre">kendall</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">x</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">y</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">censors</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">None</span></span></em><span class="sig-paren">)</span></dt>
<dd><dl class="simple">
<dt>Name</dt><dd><p>kendall</p>
</dd>
<dt>Purpose</dt><dd><p>Compute Kendall’s tau correlation coefficient following Akritas &amp; Siebert
(1996) MNRAS 278, 919-924, accounting for left-censored data (i.e., data
with upper limits).</p>
</dd>
<dt>Arguments</dt><dd><dl class="field-list simple">
<dt class="field-odd">x (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>1xN array of independent variable, containing either
measured values or detection limits</p>
</dd>
<dt class="field-even">y (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>1xN array of dependent variable, containing either
measured values or detection limits</p>
</dd>
</dl>
</dd>
<dt>Keyword Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">censors (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>2xN array containing censors of <cite>x</cite> and <cite>y</cite> with 1
representing an uncensored datum and 0 representing
a left-censored (upper-limit) datum. Default is
uncensored (2xN array of 1s).</p>
</dd>
</dl>
</dd>
<dt>Returns</dt><dd><dl class="field-list simple">
<dt class="field-odd">tau (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>Kendall’s tau correlation coefficient, accounting for
upper limits on data</p>
</dd>
<dt class="field-even">p (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>probability that the null hypothesis (no correlation) is true</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

<h3>tau_conf</h3>
<dl class="py function">
<dt class="sig sig-object py" id="kendall.tau_conf">
<span class="sig-prename descclassname"><span class="pre">kendall.</span></span><span class="sig-name descname"><span class="pre">tau_conf</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">x</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">y</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">x_err</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">None</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">y_err</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">None</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">censors</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">None</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">p_conf</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">0.6826</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">n_samp</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">10000</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">method</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">'montecarlo'</span></span></em><span class="sig-paren">)</span></dt>
<dd><dl class="simple">
<dt>Name</dt><dd><p>tau_conf</p>
</dd>
<dt>Purpose</dt><dd><p>Determine confidence intervals on Kendall’s tau with left-censored data by
bootstrapping values of x and y. Kendall’s tau calculated following
Akritas &amp; Siebert (1996) MNRAS 278, 919-924.</p>
</dd>
<dt>Arguments</dt><dd><dl class="field-list simple">
<dt class="field-odd">x (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>1xN array of independent variable, containing either
measured values or detection limits</p>
</dd>
<dt class="field-even">y (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>1xN array of dependent variable, containing either
measured values or detection limits</p>
</dd>
</dl>
</dd>
<dt>Keyword Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">censors (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>2xN array containing censors of <cite>x</cite> and <cite>y</cite> with 1
representing an uncensored datum and 0 representing
a left-censored (upper-limit) datum. Default is
uncensored (2xN array of 1s).</p>
</dd>
<dt class="field-even">p_conf (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>two-sided  probability interval of the desired confidence
interval. Default is 0.6826 (1-sigma).</p>
</dd>
<dt class="field-odd">n_samp (<em>int</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>number of samples to draw. Default is 10^4.</p>
</dd>
<dt class="field-even">method (<em>str</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>‘montecarlo’ for Monte Carlo sampling of uncertainties or
‘bootstrap’ for bootstrapping of measurements.
Default is ‘montecarlo’.</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

</section>

  </body>
</html>