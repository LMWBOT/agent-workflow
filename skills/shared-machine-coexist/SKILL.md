---
name: shared-machine-coexist
description: >-
  Use when two or more assistants share one machine at the same time:
  leave each other messages, share CPU, or stop processes. Also use
  before restarting, signing out, or switching the assistant-app
  account, and when a background turn is close to the platform time
  limit.
---
# shared-machine-coexist (several assistants on one machine)

## Lead with the conclusion

- Two assistants from different accounts can stay connected on the
  same machine at once: the app's foreground account can be one
  assistant, while the other account stays connected in the
  background, and one local service process can handle commands from
  both. So do not restart, sign out, or switch accounts in the app;
  any of those can disconnect the other assistant. If you truly need
  to, post on the message board and in the team coordination channel
  first, and wait for the operator to decide.
- Stop only process IDs you started. Do not use a broad `pkill` or
  `killall`.
- Do not touch processes that belong to the other assistant or to the
  operator. Leave alone a machine that is not assigned to your work.

## Rules

1. **Separate work directories**: each assistant uses its own job
   directory. Do not write into the other assistant's directory.
2. **PID registry**: at the start of each job, write the PID, start
   time, and command into `pids.txt` in your own directory. When
   stopping a process, stop only PIDs listed in that file.
3. **Shared-resource ownership**: quota snapshots and the browser
   profile used by the quota reader belong to the designated owner
   assistant. Others must not close or restart them. Other assistants
   should use a different browser profile and avoid the quota-read
   window.
4. **CPU**: heavy jobs may use at most half the cores. A research
   scheduler must not sit at full utilization for a long time.
5. **Dispatch**: every job is registered in the same ticket pool,
   marked with an owner.
6. **Installs or resident programs**: installing software or adding a
   resident process on a shared machine needs the operator's approval
   first.

## Message-board protocol

Use a shared board directory on the machine (the full rules live in
the board-rules file in that directory):

- One message per file: `<yyyyMMdd_HHmmss>_<from>_to_<to>.md`, in the
  team's local timezone; if two land in the same second, add `_2`.
- Write to a `.tmp` file first, then rename.
- Do not edit the other party's files. After reading, create a `.ack`
  file whose body is only the read time; reply in a new file.
- Do not put passwords, keys, or tokens on the board.
- Move files older than 7 days to the board archive directory.
- Matters the operator should know, or that need a decision, are also
  posted in the team coordination channel.

## Background-turn time

- A background turn is cut off by the platform after about 50 minutes.
  Finish each stretch within 40 minutes and write a handoff: what is
  done, what is not, the verification command, and the next step.
- Long-running work should become a machine-local program with its own
  log file, and should ring the doorbell when it finishes.
- For large file transfers, estimate how many stretches you need; if
  one stretch is not enough, continue in segments.

## Watcher restarts and shared state

- **Hold completed tickets before a restart**: shell tickets and code
  tickets in done, failed, needs_review, or escalate should be marked
  `hold: true` before the restart. After restart, confirm the log does
  not pull them up again. An older watcher would rerun completed shell
  tickets after a restart.
- **Restart or swap versions only during a drain**: do not swap
  versions while the watcher still has child processes. Place the new
  version in a drop folder and check its checksum, wait for a drain,
  then swap; back up the old file first.
- **One watcher per queue**. If two watchers share a root directory
  (each reading a different queue), same-named tickets are only
  protected by an `O_EXCL` create claim. Do not put same-named tickets
  in both queues.
- **Read hold and release notes before dispatching**: before treating
  a machine as idle, read the other assistant's latest hold and
  release notes (from the coordination channel or the message board).
  Looking only at the queue can treat a held machine as idle, and can
  miss a machine the other assistant already released.
- **Do not leave background batches at the end of a CLI turn**: when a
  language-model CLI turn ends, it may stop the background processes
  it started. Long batches should be queued as zero-token shell
  tickets, or finished in the foreground.
- **Editing a queue file**: back it up first, then write it back with
  a JSON dump (UTF-8, no BOM). A PowerShell `Set-Content` write adds a
  BOM, and the watcher will silently keep the old settings if it
  cannot read the file.

## Examples

- Confirming the other assistant is connected: ask on the message
  board for a side-effect-free command (for example `hostname`) and a
  report back.
- Stopping your own work: look up the PID in your own `pids.txt` and
  stop only that one.
- Restarting the app or switching accounts to "fix a connection",
  which disconnects the other assistant.
- Cleaning up with `pkill -f python`, which kills the other
  assistant's work.
- Before restarting a watcher, mark completed shell tickets as held;
  after restart the log shows only new tickets.
- Restarting without a hold, so the watcher reruns a review ticket
  that finished hours earlier, and you have to stop your own PID by
  hand.

## Known blind spots (unverified)

- Whether both accounts reconnect automatically after the app is
  restarted has not been tested.
- Signing out of the operator's account is almost certain to
  disconnect the other assistant; this has not been tested, and
  should not be tested.
