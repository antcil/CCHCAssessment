## Running the App on a Fresh Linux Machine


The instructions below assume:


- You have a minimal Linux installation with no Python installed
- You want to use the included and fixed `pyproject.toml`
- You want to run the Dash app and access it locally or remotely (without port forwarding)


---

All commands listed should be entered into the bash terminal

### 1. Install Python, Git, and basic tools

For **Ubuntu/Debian-based systems**:

```bash
sudo apt update
sudo apt install -y python3 python3-venv python3-pip git
```


For **Fedora/RHEL-based systems**:

```bash
sudo dnf install -y python3 python3-venv python3-pip git
```


Verify installation:


```bash
python3 --version
pip3 --version
```


### 2. Clone the repository


```bash
git clone https://github.com/Cobbs-Creek-Healthcare/Assessment-debugging
cd Assessment-debugging
```


### 3. Create and activate a virtual environment


```bash
python3 -m venv .venv
source .venv/bin/activate
```


You should now see your shell prompt begin with:


```
(.venv)
```


### 4. Install dependencies using `pyproject.toml`


```bash
pip install .
```


This installs all required dependencies such as Dash, NumPy, and pandas as defined in `pyproject.toml`.


Verify:


```bash
pip list
```


### 5. Run the Dash app


```bash
python main.py
```


By default, Dash runs on:


```
http://127.0.0.1:8050/
```


Open this in a web browser on the same machine.


### 6. Accessing the app remotely (optional)


If you want to access this Dash app from another machine (without SSH port forwarding), update the server host in `main.py` so it listens on all interfaces:


Find the block at the bottom:


```python
if __name__ == "__main__":
    app.run_server(debug=True)
```


Replace it with:


```python
if __name__ == "__main__":
    app.run_server(host="0.0.0.0", port=8050, debug=False)
```


Restart the app:


```bash
python main.py
```


Then open it from another device using the server’s IP address:


```
http://<server-ip>:8050/
```


Make sure the server allows inbound traffic on port 8050 (for example, via your firewall or cloud provider settings).



This setup ensures the Dash app works reliably on a clean Linux system with no previous Python installation.