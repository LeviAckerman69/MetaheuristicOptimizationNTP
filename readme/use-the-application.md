---
description: Create a TSP problem, configure the population, and evolve routes.
---

# Use the application

## Use the application

{% stepper %}
{% step %}
### Define the problem

Add towns by left-clicking an empty canvas. Drag a town to move it. Right-click a town to remove it.

Use **Towns → Manage towns…** to edit names and coordinates. Use **Towns → Clear towns…** to remove every town after confirmation.

At least three towns are required. Changing towns clears the current population and experiment.
{% endstep %}

{% step %}
### Create a population

Select **Configure…** and enable at least one crossover and mutation operator. Set a population **Size** of at least 5. The default is 100.

Select **Create population** to generate random routes. The list orders routes from shortest to longest. Select a route to draw it on the canvas.
{% endstep %}

{% step %}
### Evolve routes

Select **Step** to complete one evolution step. Select **Evolve** to run continuously. The button becomes **Stop**.

Stopping and restarting retains the same experiment. The problem and configuration remain locked while evolution runs.
{% endstep %}

{% step %}
### Save a run

Log in, stop evolution, then select **Runs → Save current run…**. Enter a name and optional notes.

Use **Runs → Run history…** to review saved runs.
{% endstep %}
{% endstepper %}
