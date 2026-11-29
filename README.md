# AI Opposition Register — North Carolina sample

A structured register of US moratoria, bans, zoning and permit
denials, ballot measures and enacted restrictions on data centers
and large AI compute facilities, one record per government action,
with jurisdiction, status, dates, MW thresholds and affected MW
where a source states them, the instrument, and the companies and
projects named in the record.

**Seller of record: Granary Data.** Full register and research
note: https://granarydata.pages.dev/opposition/

This repository holds the register's North Carolina sample — all
33 North Carolina records — in CSV and JSON, under the sample's
own evaluation terms (see `LICENSE`).

---
# North Carolina sample — AI Opposition Register

Sample for evaluation. Granary Data.

This sample contains every North Carolina record in the AI
Opposition Register: local and state government actions that
restrict, pause, deny or prohibit data centers and large AI compute
facilities. One record is one action by one jurisdiction.

## Coverage in this sample

- Records: 33
- Verification split: 22 VERIFIED, 11 REPORTED
- By status: enacted 28, expired 2, defeated 1, proposed 1,
  rescinded 1
- By action type: moratorium 31, ban 1, restriction 1
- By jurisdiction level: municipal 19, county 14

The full register holds 218 records across 41 states: 131 VERIFIED
and 87 REPORTED. Of the 168 enacted records in the full register,
106 are VERIFIED.

## What the labels mean

- VERIFIED: the primary document was read. That means the ordinance
  or resolution text, council or board minutes, an official agenda
  packet, enacted bill text, an executive order, certified election
  results, a court judgment, or an official county or city release
  stating the action.
- REPORTED: the record rests on a secondary source, such as local
  news, a tracker, or a law firm summary. Every REPORTED record
  carries a verification note that documents the attempt: sources
  tried and date.

Records state what the source states. MW figures appear only where
a source states them.

## Fields

- record_id: stable identifier for the record (AOR-NNNN).
- state: US state postal code.
- county: county name, where the jurisdiction is a county or sits
  in a named county.
- municipality: city, town, or township name, where the
  jurisdiction is municipal.
- jurisdiction_level: state, county, municipal, or tribal.
- action_type: moratorium, ban, zoning denial, restriction, state
  legislation, ballot measure, project withdrawal, state order, or
  permit denial.
- status: enacted, proposed, defeated, expired, rescinded, or
  withdrawn.
- action_date: date of the vote, adoption, or order, as the source
  states it (YYYY-MM-DD).
- end_date: date the action ends or ended, where a source states
  one. Blank where no end date is stated.
- mw_threshold: facility size threshold the action applies to, in
  megawatts, where a source states one. Blank otherwise.
- mw_affected: capacity of a named project affected by the action,
  in megawatts, where a source states it. Blank otherwise.
- project_name: named project affected, where the record names one.
- companies: companies named in the record, as named in the source.
- instrument: the legal instrument, such as an ordinance number,
  resolution number, or executive order, where a source states one.
- detail: short factual summary of the action.
- source_name: name of the source the record rests on.
- source_url: URL of that source.
- verification: VERIFIED or REPORTED, as defined above.
- retrieved_date: date the source was retrieved (YYYY-MM-DD).
- verification_note: for VERIFIED records, what primary document
  was read; for REPORTED records, the documented verification
  attempt.

## Files

- sample-nc.csv: the 33 records, comma separated, header row
  included.
- sample-nc.json: the same 33 records as a JSON array of objects
  with the same field names.

## License

Sample for evaluation. Provided to evaluate the AI Opposition
Register. Do not redistribute. Figures and statuses are as of the
retrieval dates on each record; government actions change, and the
full register is refreshed on a monthly cycle.
