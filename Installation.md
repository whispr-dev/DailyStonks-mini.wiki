Installation
Get DailyStonks-mini running on your machine with these steps:
Prerequisites

Python 3.7+ (recommended: 3.10.11 via pyenv-win)
Git (for cloning the repo)

Steps

Clone the repository:git clone https://github.com/whispr-dev/DailyStonks__mini.git
cd DailyStonks__mini


Install dependencies:pip install -r requirements.txt


requirements.txt includes: yfinance==0.2.65, scikit-learn==1.7.2, matplotlib==3.10.6, numpy==2.3.3, pandas==2.3.2, readchar==4.2.1, PyQt5==5.15.11.


Verify setup:python Real-Time_DailyStonks_mini.py --help



Troubleshooting

Missing deps? The script auto-detects and prompts for install.
Windows users: Use .\venv\Scripts\Activate.ps1 for virtual env.
