.PHONY: image image_base major minor patch dev login push ver build upload docv

BDIR = container
LOCKDIR = $(BDIR)/.lockfiles
IMAGE_LOCK = $(LOCKDIR)/image.lock

VERSION_FILE = pyproject.toml
DOCS_VERSION_FILE = docs/VERSION.txt
VERSION = $(shell eo-semver get -f $(VERSION_FILE))
DOCS_VERSION = $(shell 	eo-semver get -f $(DOCS_VERSION_FILE))
OUTFILE = dist/eo4eu_comm_utils-$(VERSION).tar.gz

REG_ENDPOINT = registry.apps.eo4eu.eu/eo4eu/eo4eu-provision-handler/utils/eo4eu-comm-utils
TAG = latest

image: $(IMAGE_LOCK)
build: $(OUTFILE)

$(IMAGE_LOCK): ./eo4eu_comm_utils/* $(BDIR)/Dockerfile pyproject.toml
	docker build -t $(REG_ENDPOINT):$(TAG) -f $(BDIR)/Dockerfile .
	touch $@

$(OUTFILE): ./eo4eu_comm_utils/* pyproject.toml
	python3 -m build .

major:
	@eo-semver inc -f $(VERSION_FILE) -p 0 -fmt "%s\n"
	@eo-semver set -f $(DOCS_VERSION_FILE) -v 1

minor:
	@eo-semver inc -f $(VERSION_FILE) -p 1 -fmt "%s\n"
	@eo-semver set -f $(DOCS_VERSION_FILE) -v 1

patch:
	@eo-semver inc -f $(VERSION_FILE) -p 2 -fmt "%s\n"
	@eo-semver set -f $(DOCS_VERSION_FILE) -v 1

dev:
	@eo-semver inc -f $(VERSION_FILE) -p dev -fmt "%s\n"
	@eo-semver set -f $(DOCS_VERSION_FILE) -v 1

docv:
	@eo-semver inc -f $(DOCS_VERSION_FILE) -p 0 -fmt "%s\n"

ver:
	@echo $(VERSION)
	@echo docs $(VERSION).v$(DOCS_VERSION)

push: $(IMAGE_LOCK)
	docker push $(REG_ENDPOINT):$(TAG)

check:
	python3 -m compileall ./eo4eu_comm_utils

upload: build
	python3 -m twine upload \
		"dist/eo4eu_comm_utils-$(VERSION).tar.gz" \
		"dist/eo4eu_comm_utils-$(VERSION)-py3-none-any.whl" \
