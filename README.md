<h1>Concrete Bridge Deck Crack Detection</h1>

<p>A Streamlit web app that checks if a concrete surface is cracked or non-cracked, using two TensorFlow models working together</p>

<p><em>GET 324 Mini Project, Group EE19</em></p>

<hr>

<h2>What It Does</h2>
<p>
Upload a photo of a concrete surface. The app first checks that the photo actually looks like concrete,
then predicts whether the surface is cracked or non-cracked, along with a confidence percentage.
</p>

<h3>How It Works</h3>
<ul>
  <li>The image is resized to 120 x 120 and normalized to values between 0 and 1</li>
  <li>An anomaly detector (an autoencoder) checks if the image looks like a concrete surface at all, by comparing its reconstruction error to a stored threshold</li>
  <li>If the image passes that check, a separate crack detection model predicts Cracked or Non-Cracked</li>
  <li>Predictions with confidence between 0.4 and 0.6 are flagged as uncertain instead of forcing an answer</li>
</ul>

<h3>Built With</h3>
<ul>
  <li>Python</li>
  <li>TensorFlow / Keras</li>
  <li>Streamlit</li>
  <li>NumPy and Pillow</li>
</ul>

<hr>

<h2>How To Set It Up</h2>

<h3>1. Clone the repo</h3>
<pre>
git clone https://github.com/shugabright565/EE19-Project.git
cd EE19-Project/EE19
</pre>

<h3>2. Install dependencies</h3>
<pre>
pip install -r requirements.txt
</pre>

<h3>3. Make sure the model files are present</h3>
<p>
These files need to sit in the same folder as <code>app.py</code>:
</p>
<ul>
  <li><code>crackDetectionModel.keras</code></li>
  <li><code>anomalyDetector.keras</code></li>
  <li><code>anomalyThreshold.txt</code></li>
</ul>

<h3>4. Run the app</h3>
<pre>
streamlit run app.py
</pre>
<p>
Open the local link shown in your terminal (usually <code>http://localhost:8501</code>), upload a photo
of a concrete surface, and view the result.
</p>

<hr>

<h2>Known Limitations</h2>
<ul>
  <li>Only works on still images, no live camera or video support</li>
  <li>Confidence score reflects the model's certainty, not an actual measurement of crack width, depth or severity</li>
  <li>The anomaly threshold is a fixed value and may need recalibrating if used on a different set of images</li>
  <li>This is a screening aid built for a class project not a replacement for certified structural inspection</li>
</ul>

<hr>

<h2>Contributors</h2>

<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Reg Number</th>
      <th>Github Username</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Asuquo, Pauline Emmanuel</td>
      <td>22/EG/EE/1959</td>
      <td>pauline123-web</td>
    </tr>
    <tr>
      <td>Joe, Abraham Etim</td>
      <td>22/EG/EE/1979</td>
      <td>abrahamjoe597-cloud</td>
    </tr>
    <tr>
      <td>Okon, Ephraim Nsemeke</td>
      <td>22/EG/EE/1989</td>
      <td>ephynoko10</td>
    </tr>
    <tr>
      <td>Udoumoren, Sitoabasi Edem</td>
      <td>22/EG/EE/1999</td>
      <td>heaven-5</td>
    </tr>
    <tr>
      <td>Raphael, Abasiekeme Nkanga</td>
      <td>22/EG/EE/2009</td>
      <td>Randyfx01</td>
    </tr>
     <tr>
      <td>Robson, Israel Bassey</td>
      <td>22/EG/EE/2019</td>
      <td>Israelrob01</td>
    </tr>
    <tr>
      <td>Emaido, Emmanuel Ediomo</td>
      <td>22/EG/EE/2039</td>
      <td>Emaidojnr</td>
    </tr>
    <tr>
      <td>Kokobassey, David Bassey</td>
      <td>22/EG/EE/2049</td>
      <td>Kokobdavid-alt</td>
    </tr>
    <tr>
      <td>Uche, Unity Nwafor</td>
      <td>22/EG/EE/2059</td>
      <td>ucheunity5-spec</td>
    </tr>
      <tr>
      <td>Arikibe, Bright Ugochukwu</td>
      <td>22/EG/EE/2069</td>
      <td>shugabright565</td>
    </tr>
    <tr>
      <td>Afahaene, Christopher Okon</td>
      <td>22/EG/EE/2079</td>
      <td>Ebulience2023</td>
    </tr>
    <tr>
      <td>Akpakpan, Emmanuel Aniefiok</td>
      <td>22/EG/EE/2109</td>
      <td>emmanuel889-sketch</td>
    </tr>
      <tr>
      <td>Ekamba, Ifiok Inok</td>
      <td>22/EG/EE/2119</td>
      <td>Ekamba1</td>
    </tr>
  </tbody>
</table>

<hr>

<h2>Team Perspectives</h2>
<p>
Crack detection is a small but important example of how engineering and technology intersect to solve
real world problems. A model that can flag cracked concrete quickly and consistently gives engineers
more time to focus on decision making rather than routine visual inspection. Even a simple
classification system can meaningfully support structural safety and maintenance planning, especially
where regular manual inspections are not always feasible
</p>

<hr>

<h2>License</h2>
<p>For academic use only, as part of the GET 324 course</p>
