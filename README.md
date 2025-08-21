<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Blockchain Voting</title>
</head>
<body>
  <h1>Vote Now</h1>
  <form id="voteForm">
    <label>Voter ID:</label><br>
    <input type="text" id="voter_id" required><br><br>
    <label>Candidate:</label><br>
    <input type="text" id="candidate" required><br><br>
    <button type="submit">Submit Vote</button>
  </form>

  <p id="response"></p>

  <script>
    document.getElementById('voteForm').addEventListener('submit', async function (e) {
      e.preventDefault();
      const voter_id = document.getElementById('voter_id').value;
      const candidate = document.getElementById('candidate').value;

      const res = await fetch('/vote', {
        method: 'POST',
        headers: {'Content-Type': 'application/json'},
        body: JSON.stringify({voter_id, candidate})
      });

      const data = await res.json();
      document.getElementById('response').textContent = data.message || "Vote submitted!";
    });
  </script>
</body>
</html>
