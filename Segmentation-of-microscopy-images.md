
### Getting started

* E-mail Pär Halje to get a login to the server alap700.srv.lu.se.

* Using a terminal, login to the server:

<pre>ssh alap700.srv.lu.se</pre>

* Go to the correct folder:

<pre>cd /srv/data/Analysis/ImageSegmentation</pre>

* Activate the Python environment: 

<pre>
source /srv/data/Resources/Python/anaconda3/bin/activate
conda activate multipark
</pre>

Now you are ready to do image segmentation!

### Example: Segmenting TH-stained cells in substantia nigra
Below is an example showing how to use a model trained on identifying TH-stained cells in substantia nigra:

<pre>
python ./toolbox/infer_yolo.py --model './models/th-stained-dopamine-neurons-v3-medium.pt' --input-path './th-cells/images' --output-path './th-cells/inference1' --sliding-window --no-boxes --no-colors --no-display --save-image --save-geojson --conf '0.5'
</pre>

The option `--input-path './th-cells/images'` tells the script to process all images in the folder `/srv/data/Analysis/ImageSegmentation/th-cells/images`

The option `--output-path './th-cells/inference1'` tells the script to save the results to the folder `/srv/data/Analysis/ImageSegmentation/th-cells/inference1`

You can type `python ./toolbox/infer_yolo.py --help` to get more information on what the other options do.