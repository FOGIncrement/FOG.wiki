If roles:

Have their own tick rates

Modify certain resources

Scale as numbers increase

Don’t have independent internal state

Don’t have per-role AI

Then you still don’t need them to be classes.

You need structured definitions + a good simulation loop.

The Key Insight

Even if each role has:

Different production rates

Different scaling formulas

Different resource outputs

Different tick behaviour

They are still just mathematical definitions.

Classes are useful when something has:

Identity

Lifecycle

Mutable internal state

Behaviour that depends on previous internal behaviour

Your roles don’t. They just affect numbers.

What You Actually Need

You need a richer role definition format.

Something like this:

export const ROLE_DEFINITION_BY_ID = {
  hunters: {
    id: 'hunters',
    label: 'Hunters',

    tickRate: 1, // seconds

    production: {
      food: {
        base: 5,
        scaling: (count) => count
      }
    }
  },

  ritualists: {
    id: 'ritualists',
    label: 'Ritualists',

    tickRate: 0.5,

    production: {
      faith: {
        base: 3,
        scaling: (count, state) =>
          count * (1 + state.corruption * 0.1)
      }
    }
  }
};

That gives you:

Per-role tick speed

Per-resource output

Custom scaling logic

Access to global state if needed

Still no class.

How You Handle Different Tick Rates

You don’t give each role its own timer.

That’s messy.

Instead, you run one global tick and accumulate time per role.

Example concept:

roleRuntimeState = {
  hunters: { accumulator: 0 },
  ritualists: { accumulator: 0 }
};

Then in your main loop:

function runTick(dt) {
  for (const roleId in gameState.population.roles) {
    const roleDef = ROLE_DEFINITION_BY_ID[roleId];
    const runtime = roleRuntimeState[roleId];

    runtime.accumulator += dt;

    if (runtime.accumulator >= roleDef.tickRate) {
      processRole(roleId);
      runtime.accumulator -= roleDef.tickRate;
    }
  }
}

That handles 30 roles cleanly.

Still zero need for classes.

When A Role Class WOULD Be Justified

If roles start having:

Internal cooldown abilities

Temporary states

Status effects

XP and leveling

Unlockable skill trees per role

Independent progression

Then you’d want:

class RoleInstance

Because now it has internal state and behaviour.

Right now, yours don’t.

They’re economic formulas.

Important Performance Note

20–30 roles is nothing.

What matters is:

How often you tick

How many calculations per tick

Avoiding per-follower loops

As long as you’re doing:

30 roles × simple math

That is trivial.

Even at 10 ticks per second.

The Real Architectural Answer

Use:

Static role definitions

A runtime role state object (for accumulators etc.)

One central simulation engine

Don’t instantiate roles unless they become entities.