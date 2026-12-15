

- Contract: request fields, limits and response names in `app/main.py` match the README and
  `/openapi.json`; 200 / 422 / 503 confirmed in the D1.C demo. Evidence: <Day 1 run link>
- Failure and repair: `score > 0.5` made `test_threshold_boundary` fail (red: <red run link>);
  restoring `>=` made it pass (green: <green run link>). The test itself was not changed.
- Feedback: review requested on PR #1 on 15 Dec 2026; no reviewer comment from a friend to add fix the code.
  This section will be updated with the comment and my response once the review happens.
- Limit: the tests use fixed synthetic tickets. They prove the service behaves as designed,
  not that the model is accurate or fair on real tickets, and nothing covers auth or drift.
''')


