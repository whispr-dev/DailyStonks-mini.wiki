Usage
Run DailyStonks-mini from the command line to plot stocks and forecast trends.
Basic Command
python Real-Time_DailyStonks_mini.py AAPL

Options

--forecast: Enable AI trend forecast (default: off).
--days DAYS: Set historical days (default: 60).
--forecast-days FORECAST_DAYS: Forecast length (default: 5).
--theme {light,dark,cyberpunk}: Choose a theme (default: light).
--export: Save chart as PNG (default: off).
--debug: Enable debug output (default: off).

Examples

Basic chart: python Real-Time_DailyStonks_mini.py TSLA
Forecast with cyberpunk theme: python Real-Time_DailyStonks_mini.py AAPL --forecast --theme cyberpunk
Export 90-day chart: python Real-Time_DailyStonks_mini.py NVDA --days 90 --export

Output
Check the [Sample Outputs](https://grok.com/c/6423618e-d037-4cf8-9d97-1ae0e9198d37#) for TSLA and AAPL charts!