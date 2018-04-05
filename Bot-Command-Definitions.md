1. !start: starts a new arena run, open for predictions. Creates new record in Run table.
2. !predict [number of wins]: user predicts a number of Arena wins from 0-12. Check for a current run, if none, prediction not allowed. Check if user has already predicted this run, if so update current prediction (i.e., query UserID and RunID, if row exists, UPDATE). This command should insert a prediction with the RunID and UserID into Prediction table. Only allow predictions
3. !close: predictions are no longer allowed. Check for a current run, if none, nothing to close. !close should indicate current run is closed in Run table (i.e., the run is no longer current).
4. !top10
5. !stop [number of wins]: stops the current Arena run, awards points to Users with correct prediction.