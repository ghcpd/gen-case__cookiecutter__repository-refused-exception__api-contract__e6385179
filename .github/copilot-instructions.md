# Workflow

The environment variable `DEPS_IMAGE` contains the Docker image with all dependencies pre-installed.
**All project code and tests MUST run inside this container:**

```bash
docker run --rm -v "$(pwd):/repo" -w /repo "$DEPS_IMAGE" python3 -m pytest tests/test_pre_prompt_hooks.py::test_run_pre_prompt_python_hook_fail tests/test_prompt.py::TestPrompt::test_prompt_for_config_with_human_prompts[ASCII default prompt/input] tests/test_prompt.py::test_prompt_should_ask_and_exit_on_user_no_answer tests/test_prompt.py::test_prompt_should_ask_and_keep_repo_on_no_reuse -xvs
```

Do NOT `pip install` on the host — the container already has everything.
Make sure all tests passed after making changes.
