![PYRO DevWorks — Python, Backend, Linux](./pyro-banner.png)

I'm learning **Python backend development** on Linux Mint. I like taking everyday problems, like counting stock across warehouse shelves, and turning them into small Python programs.

## The test I missed

I wrote a salary calculator that accepted a `months` argument and multiplied the monthly salary by `12` anyway. For a full year, the answer looked perfect.

<details>
<summary><strong>What happens with six months?</strong></summary>

At 1,000 per month, a hardcoded multiplier passes one of these cases.

| Months | Expected total | With a hardcoded 12 |
| ---: | ---: | ---: |
| 12 | 12,000 | 12,000 |
| 6 | 6,000 | 12,000 |
| 1 | 1,000 | 12,000 |

The six-month case exposes the bug without changing the monthly salary.

</details>

That one stuck with me. Now when I practice writing functions, I ask which input could make a wrong solution look right.

## What I'd like to work on

I'm interested in small Python command-line tools, especially projects where I can help test edge cases or improve the setup instructions for Linux users.
