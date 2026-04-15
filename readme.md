## To run backend
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
pip install "fastapi[standard]"
fastapi dev

## To run frontend
cd frontend
npm install
npm run dev