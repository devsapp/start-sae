.PHONY: build push

build:
	docker build --pull -t "$${IMAGE:?Set IMAGE to your registry path and tag}" .

push:
	docker push "$${IMAGE:?Set IMAGE to your registry path and tag}"
