# NL Injury Tracker DB

A community-maintained MLB National League injury database, tracking updates for NL stars and beyond.

## Purpose

This repository serves as a central, community-editable resource for tracking injury updates on National League players. It is designed to be kept up-to-date by contributors, providing a reliable historical and current record of player health statuses, injury timelines, and return information.

## How to Contribute

1. **Fork the repository** and create a new branch for your changes.
2. **Update or add** injury data in the `injury-updates.json` file.
3. **Submit a pull request** with a clear description of what was changed and why.
4. If reporting a new injury, include the **date**, **details**, **rehab timeline**, and **source** where available.

## Data Format

Each player entry in `injury-updates.json` includes:

- **name**: Full player name
- **team**: Current team
- **position**: Playing position
- **status**: Overall current status (Active, IL, Rehab, etc.)
- **current_injury**: Details of any active injury (type, date, source)
- **injury_history**: Chronological list of past injuries
- **rehab_timeline**: Key dates and milestones in recovery
- **return_status**: Latest update on return-to-play expectations
- **notes**: Additional context
- **source**: Media sources for the data

## Players Currently Tracked

| Player | Team | Position |
|--------|------|----------|
| Ronald Acuña Jr. | Atlanta Braves | Outfielder (Right Field) |
| Mookie Betts | Los Angeles Dodgers | Shortstop |
| Freddie Freeman | Los Angeles Dodgers | First Base |

## Latest Updates (as of August 30, 2025)

| Player | Injury | Status |
|--------|--------|--------|
| Ronald Acuña Jr. | Left knee ACL surgery recovery | On IL; rehab in progress; expected return early-to-mid July 2025 |
| Mookie Betts | Stomach illness recovery (lost 15-18 lbs) | Returned to active play; vulnerable to lingering effects |
| Freddie Freeman | Wrist contusion (resolved), neck stinger (resolved), chronic ankle | Active; day-to-day monitoring |

## License

This project is open source and available for community use.