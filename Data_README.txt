TPM028B Assignment 1
Data format

Read Assignment1.pdf for the operating rules and submission requirements.
case01 and case02 are the main instances. case03 is the optional challenge.
The same file is used for all three scenarios. All visit and array indices
start at zero. IDs are strings.

JSON FIELDS

  name                       Instance ID.
  lockers                    Array of locker IDs.
  parcels                    Records with id, origin and destination.
  transshipment_lockers      Candidate transshipment lockers: locker ID and
                             fixed selection cost. Other lockers cannot be
                             selected.
  max_transshipment_lockers  Maximum number of transshipment lockers selected.
  max_job_distance           Distance limit L of a delivery job, in km.
  van_capacity               Van capacity Q in parcels.
  period_boundaries          Four times defining morning, afternoon, evening.
  corridors                  Directed corridors with id, origin, destination,
                             length (km) and cost (fixed daily activation).
  crowdshippers              Journeys with id, outside_weight and visits.
                             Each visit has locker and time. Consecutive
                             visits are joined by the corridor with the same
                             origin and destination.
  offers                     The complete list of offers that may be
                             presented: crowdshipper and parcel IDs, pickup
                             and dropoff visit indices of that crowdshipper,
                             weight, and payment if accepted.
  van_routes                 Routes with id, fixed daily cost and visits.
                             Each visit has locker, arrival and departure.
                             At the final visit departure is null.
                             Scenario B only.

UNITS

Times are minutes after 08:00. The boundaries [0, 240, 480, 720] correspond
to 08:00, 12:00, 16:00 and 20:00. The morning and the afternoon end just
before the next period starts. The evening includes 20:00. All costs and
payments are in the same monetary unit. The fixed cost of a van route covers
its complete cycle.

ORDER OF THE NETWORK DECISIONS (tie-breaking priority 4)

Compare the network decisions one by one in this order:
  1. transshipment locker selections, in the order of the lockers array;
  2. corridor activations, in the order of the corridors array;
  3. in Scenario B, van route selections, in the order of the van_routes array.
For each decision, not selected (0) is preferred to selected (1).
