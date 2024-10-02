Occasionally, if your TSV file is too large, standalone taxSun might keep refusing to process your files. In this case, it might be useful to download and run taxSun on your computer as follows. Please note that this tutorial assumes that you have Python/pip and Node.js/npm installed.

### Setting up the frontend (only needs to be done once).
1. Clone the standalone frontend repository (this repository) to your machine by choosing a folder, opening a terminal in it, and entering: `git clone https://github.com/aralids/taxSun-frontend`. Then enter `cd taxSun-frontend`.

2. Install the frontend requirements by entering `npm install` in the terminal.

3. Open the file _taxSun-frontend/src/App.tsx_ in a code editor. You'll see the following two first lines:
<p>
<img src="https://github.com/aralids/taxSun-frontend/blob/main/wiki_material/run-locally-1.png" width="600"/>
</p>

Comment out the first line, and uncomment the second one, like so: 
<p>
<img src="https://github.com/aralids/taxSun-frontend/blob/main/wiki_material/run-locally-2.png" width="600"/>
</p>

Save the file and close it.

### Setting up the backend (only needs to be done once).
1. Clone the standalone frontend repository to your machine by choosing a folder, opening a terminal in it, and entering: `git clone https://github.com/aralids/taxSun-backend`. Then enter `cd taxSun-backend`.

2. Install the virtual environment package by entering `pip install virtualenv` in the terminal.

3. Set up a virtual environment by entering `python -m venv venv`.

4. Activate the virtual environment by entering `venv\scripts\activate.bat` (for Windows) or `source env/bin/activate` (for Linux/MacOS).

5. Install the frontend requirements by entering `pip install -r requirements.txt`.


### Running the program.
1. Open a terminal in the taxSun-frontend directory.

2. In this first terminal, enter `npm run dev`.

3. Open a second terminal in the taxSun-backend directory.

4. In this second terminal, activate the virtual environment: `venv\scripts\activate.bat`.

5. Again in the second terminal, enter `python -m flask --app main.py run` (for Windows) or or `source env/bin/activate` (for Linux/MacOS).

6. Visit _localhost:5173_, and you should be able to seamlessly use the version of taxSun that now resides on your machine.

