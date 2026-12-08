.DEFAULT_GOAL := debug

BINS := battery cpu hypr_workspaces i3_workspaces network ram wifi_strength

.PHONY: run debug release check test clean fmt lint $(BINS)

# Run an individual binary: make run battery
run:
	@if [ -z "$(word 2,$(MAKECMDGOALS))" ]; then \
		echo "Usage: make run <binary>"; \
		exit 1; \
	fi
	cargo run --bin $(word 2,$(MAKECMDGOALS)) -- $(ARGS)

# Debug build
debug:
	cargo build --bins

# Optimized release build
release:
	cargo build --release --bins

# Quality checks
check:
	cargo check --all-targets

# Cleanup
clean:
	cargo clean

# Absorb binary names passed after `run`
$(BINS):
	@:
