# RISCONTRO

You do not need to understand the code. You need to be able to verify what it does.

> "It works" is an answer. "Show me" is proof.

RISCONTRO does not check whether an agent worked hard, wrote elegant code, or is convinced of the result. It checks whether what was promised exists, works, and can be verified by the person who asked for it.

Every gate has three states: PASSED (observable proof exists), BLOCKED (proof is missing or something does not work), RECORDED DEROGATION (the owner knowingly chooses to proceed without that proof). A skipped gate never becomes a passed gate. If a gate does not apply, it is recorded as NOT APPLICABLE with a written reason, never considered passed.

Sibling of FONDAMENTA, by Stefano Pirani. For people who build with AI agents without being programmers.

Italian page: https://oneornone.eu/riscontro/

## Gate 0 — The promise
Error: the agent delivers a complete application, but the very function it was commissioned for is missing. Nobody had written what "finished" really meant.
Question: what must I concretely be able to do to say you kept the promise? The answer describes an observable result, not a technical activity.
Derogation: "I authorize proceeding without defining the verifiable result. I accept the risk of receiving work that is technically complete but different from what I wanted."

## Gate 1 — The delivery
Error: the agent declares "I implemented everything", but the owner does not know where to open the result, which version they are looking at, or whether the changes are really there.
Question: where can I see and try exactly what you say you completed? Something accessible is needed, not a description.
Derogation: "I authorize proceeding without having seen the delivered result. I accept that completion is, for now, only the agent's declaration."

## Gate 2 — The proof
Error: the agent shows a perfect screen; the owner presses a button and nothing happens. The demonstration showed appearance, not function.
Question: what action can I perform myself, without your help, to prove this function really works? If a technical explanation is needed to tell whether it worked, the proof is not yet sufficient.
Derogation: "I authorize proceeding without personally performing the proof. I accept the risk that the result shown does not correspond to real function."

## Gate 3 — The contrary case
Error: a form works when every field is correct; then someone leaves a field empty, enters wrong data, or repeats an operation, and the system produces a wrong result.
Question: let me try a case where this function should refuse, stop, or report an error. What must happen? At least one meaningful proof of what should not be accepted is needed.
Derogation: "I authorize proceeding without verifying a contrary case. I accept the risk that the function works only under ideal conditions."

## Gate 4 — Persistence
Error: a user enters information, sees confirmation, and closes the application; when they return, the information is gone. The agent had verified that data appeared on screen, not that it was kept.
Question: if I close and reopen the application, do I find what must be kept? The proof must be performed by the owner, without the agent's intervention.
Derogation: "I authorize proceeding without verifying that information is kept. I accept the risk that apparently saved data may be lost when the application is closed or reopened."

## Gate 5 — Regressions
Error: the agent fixes a problem in user registration; registration now works, but a change has compromised access for already registered users. The agent verified the fix, not what the fix might have broken.
Question: after this change, does what worked before still work? The proof must cover at least the earlier functions the change could have compromised. The agent declaring it did not touch them is not enough.
Derogation: "I authorize proceeding without verifying that earlier functions still work. I accept the risk that the change introduced problems in parts of the product that worked before."

## Gate 6 — The boundary
Error: a function works correctly, but it can be used by someone who should not, shows confidential information, or performs unauthorized actions. Working does not mean safe.
Question: who can use this function, what information can they see, and what actions must they not be able to perform? The answer must come with pertinent proof. With personal data, payments, or irreversible operations, an agent's demonstration is not a professional security verification.
Derogation: "I authorize proceeding only in an isolated test environment, without real data or irreversible operations, although access and authorization boundaries have not been fully verified. This derogation does not authorize publication or real use."

## Gate 7 — Independent proof
Error: the agent writes the work, tests it, interprets the result, and declares it correct. An error in the making can repeat identically in the verification.
Question: what proof can someone who did not build this function perform, without trusting your conclusions? It may be the owner, another agent, or a competent person. Whoever checks must be able to reach a different result from the one the author declared.
Derogation: "I authorize proceeding without independent verification. I accept that the judgement of correctness comes solely from whoever made the work."

## Gate 8 — The verdict
Error: after many changes the owner asks "so is everything ready?" and the agent says yes, without distinguishing what was proven, what was only declared, and what remains unknown.
Question: what can I consider verified, what has not been verified, and what prevents me from using the result for its intended purpose? The answer distinguishes demonstrated results, failed proofs, missing proofs, derogations still open, and limits of use.
Derogation: "I authorize closing this phase without a complete verdict. I accept that the work remains formally unverified and not authorized for real use."

## The right weight
RISCONTRO is a teaching method: it helps give things their right weight.
Every blocked gate and every problem found gets a weight, with a one-sentence reason:
- HIGH: it can harm people, data, money or real use. Deal with it now.
- MEDIUM: close it before the next important step.
- LOW: a proof is still missing, or the harm is small. It can wait.

Before assigning it, answer three questions:
1. Is it reachable? Check whether the faulty part is actually used in the environment being considered. If it is not, the weight does not drop by itself: reassess how much it matters today and write why you change it or keep it. The problem stays on record.
2. Today or tomorrow? The weight states today's risk. If the problem concerns a declared goal, add a second weight for that goal.
3. Is it proven? Keep apart the verified defect (observed or reproduced), the assumed consequence (what it could cause) and the measured impact (what it does cause, with a figure). If use is not verified or the consequence is only assumed, the weight is provisional: write which proof is missing. A provisional weight counts like any other and is not lowered just because the proof is missing.

Example: "Verified defect, assumed consequence: MEDIUM today, provisional, error log missing. HIGH for the goal of 1,000 users, confirmed: slowdown measured in the load test."

Today's weight decides what to do first, not whether a gate has passed. A low-weight gate without proof is still blocked. The weight for the goal says what must be closed before getting there.

## The right pace

> Proofs cost as much as the risk.

The method must not slow the work down. Before testing, choose the pace:
- LIGHT: for a small fix, on a separate copy or fully undoable. Test only the part touched, plus one contrary case. The record is a few lines: what is proven, what is missing, one next step.
- FULL: before merging the work into the main version or updating the live system. And always with personal data, money or irreversible operations. It takes all the tests, the independent check and the full record.

Run the full set of tests once, before merging. If a check hangs or takes much longer than expected, the agent says so at once and proposes the shortest way forward.

Broad reviews of the whole project belong to a separate reviewing agent, read-only, when the owner authorises them.

The light pace does not remove any gate: those without proof stay BLOCKED, with their weight.

## Emergency brake

> Faced with a danger, the agent may stop, never repair on its own initiative. A HIGH weight is not an authorisation.

Think of a fire alarm: anyone may press the button, but the owner authorises the repairs.

Faced with a HIGH and immediate danger, the agent may act without authorisation only to stop something. The action must meet all of these conditions:
- it is on a list the owner approved beforehand;
- it can be fully undone;
- it does not delete data, publish, spend, write to others or remove protections;
- it is reported at once: what the agent saw, what it stopped, what is not working in the meantime, how to undo it.

It may do this alone: interrupt a job of its own that is going wrong; during a release the owner has already authorised, restore the previous version if the new one does not work.

It must ask: to correct a database, change a password or edit a public text. And whenever it is in doubt.

The gate stays BLOCKED and the weight stays HIGH until the owner has seen the proof. Whoever pulls the brake cannot declare the danger over.

## The final rule
RISCONTRO does not certify that software is free of defects. It does not replace a programmer, specialist testing, or a security verification. It prevents something simpler and more frequent: confusing the confidence with which an agent answers with the quality of the work it produced.

Every derogation keeps: the skipped gate, the missing proof, the risk accepted, who authorized the skip, the date of the decision, the condition needed to close the derogation. The agent may propose a derogation. It cannot authorize it alone.

> Whoever builds may declare. Whoever verifies must be able to disprove.

— Stefano Pirani, One Or None
