<script lang="ts">
	import Icon from '@iconify/svelte';
	import { tick } from 'svelte';

	type Experience = { company: string; role: string; duration: string; description: string };
	type Education = { degree: string; fieldOfStudy: string; institution: string; year: string };
	type Project = { name: string; description: string; link: string };
	type LocationSuggestion = { label: string; subtitle: string };
	type PhotonFeature = {
		properties: {
			name?: string;
			city?: string;
			district?: string;
			county?: string;
			state?: string;
			country?: string;
			osm_key?: string;
			osm_value?: string;
			type?: string;
		};
	};
	type PhotonResponse = { features: PhotonFeature[] };

	let personal = $state({
		name: '',
		email: '',
		phone: '',
		address: ''
	});
	let locationSuggestions = $state<LocationSuggestion[]>([]);
	let locationDropdownOpen = $state(false);
	let locationSearchLoading = $state(false);
	let locationSearchError = $state('');
	let activeLocationSuggestion = $state(-1);
	let locationSearchTimer: ReturnType<typeof setTimeout> | undefined;
	let locationSearchController: AbortController | undefined;
	let summary = $state('');
	let experiences = $state<Experience[]>([
		{
			company: '',
			role: '',
			duration: '',
			description: ''
		}
	]);
	let education = $state<Education[]>([
		{
			degree: '',
			fieldOfStudy: '',
			institution: '',
			year: ''
		}
	]);
	let skills = $state<string[]>([]);
	let projects = $state<Project[]>([
		{
			name: '',
			description: '',
			link: ''
		}
	]);
	let skillDraft = $state('');
	let activeSection = $state('Personal');
	let template = $state('modern');
	let mobileMenuOpen = $state(false);
	let profilePhoto = $state('');
	let photoZoom = $state(100);
	let photoPositionX = $state(50);
	let photoPositionY = $state(50);
	let photoCropOpen = $state(false);
	let cropZoom = $state(100);
	let cropPositionX = $state(50);
	let cropPositionY = $state(50);
	let cropDragging = $state(false);
	let cropDragStart = $state({ x: 0, y: 0, positionX: 50, positionY: 50 });
	let previewOpen = $state(false);

	const sections = ['Personal', 'Summary', 'Experience', 'Education', 'Skills', 'Projects'];
	const templates = ['modern', 'minimal', 'executive', 'tech', 'no-photo'];

	function selectSection(section: string) {
		activeSection = section;
		mobileMenuOpen = false;
	}
	function formatLocation(feature: PhotonFeature): LocationSuggestion | null {
		const properties = feature.properties;
		if (
			properties.osm_key !== 'place' &&
			properties.osm_value !== 'administrative' &&
			!['city', 'county', 'state', 'country', 'village', 'town', 'suburb', 'district', 'locality', 'region'].includes(
				properties.type ?? ''
			)
		) {
			return null;
		}

		const label =
			properties.name ||
			properties.city ||
			properties.district ||
			properties.county ||
			properties.state ||
			properties.country;
		if (!label) return null;

		const subtitle = Array.from(
			new Set(
				[properties.city, properties.state, properties.country].filter(
					(part): part is string => Boolean(part) && part !== label
				)
			)
		).join(', ');
		return { label, subtitle };
	}
	async function fetchLocationSuggestions(query: string, controller: AbortController) {
		try {
			const response = await fetch(
				`https://photon.komoot.io/api/?q=${encodeURIComponent(query)}&limit=10&lang=en`,
				{ signal: controller.signal }
			);
			if (!response.ok) throw new Error(`Location search failed with status ${response.status}`);
			const data = (await response.json()) as PhotonResponse;
			locationSuggestions = Array.from(
				new Map(
					data.features
						.map(formatLocation)
						.filter((suggestion): suggestion is LocationSuggestion => suggestion !== null)
						.map((suggestion) => [`${suggestion.label},${suggestion.subtitle}`, suggestion])
				).values()
			);
		} catch {
			if (!controller.signal.aborted) {
				locationSearchError =
					"Location suggestions couldn't be loaded. You can still add a location manually.";
			}
		} finally {
			if (locationSearchController === controller) {
				locationSearchLoading = false;
				locationSearchController = undefined;
			}
		}
	}
	function searchLocations(event: Event) {
		const query = (event.currentTarget as HTMLInputElement).value.trim();
		clearTimeout(locationSearchTimer);
		locationSearchController?.abort();
		locationSearchController = undefined;
		locationSuggestions = [];
		activeLocationSuggestion = -1;
		locationSearchError = '';
		locationSearchLoading = false;

		if (query.length < 2) {
			locationDropdownOpen = false;
			return;
		}

		locationDropdownOpen = true;
		locationSearchTimer = setTimeout(() => {
			const controller = new AbortController();
			locationSearchController = controller;
			locationSearchLoading = true;
			void fetchLocationSuggestions(query, controller);
		}, 300);
	}
	function chooseLocation(label: string) {
		clearTimeout(locationSearchTimer);
		locationSearchController?.abort();
		locationSearchController = undefined;
		personal.address = label;
		locationSuggestions = [];
		locationDropdownOpen = false;
		locationSearchLoading = false;
		locationSearchError = '';
		activeLocationSuggestion = -1;
	}
	function handleLocationKeydown(event: KeyboardEvent) {
		if (event.key === 'ArrowDown' && locationDropdownOpen) {
			event.preventDefault();
			activeLocationSuggestion = Math.min(
				activeLocationSuggestion + 1,
				locationSuggestions.length
			);
		} else if (event.key === 'ArrowUp' && locationDropdownOpen) {
			event.preventDefault();
			activeLocationSuggestion = Math.max(activeLocationSuggestion - 1, 0);
		} else if (event.key === 'Enter' && activeLocationSuggestion >= 0) {
			event.preventDefault();
			if (activeLocationSuggestion === 0) {
				chooseLocation(personal.address.trim());
			} else {
				const location = locationSuggestions[activeLocationSuggestion - 1];
				if (location) chooseLocation([location.label, location.subtitle].filter(Boolean).join(', '));
			}
		} else if (event.key === 'Escape') {
			locationDropdownOpen = false;
			activeLocationSuggestion = -1;
		}
	}
	function addExperience() {
		experiences = [...experiences, { company: '', role: '', duration: '', description: '' }];
	}
	function removeExperience(index: number) {
		experiences = experiences.filter((_, i) => i !== index);
	}
	function addEducation() {
		education = [...education, { degree: '', fieldOfStudy: '', institution: '', year: '' }];
	}
	function removeEducation(index: number) {
		education = education.filter((_, i) => i !== index);
	}
	function addProject() {
		projects = [...projects, { name: '', description: '', link: '' }];
	}
	function removeProject(index: number) {
		projects = projects.filter((_, i) => i !== index);
	}
	function addSkill() {
		const value = skillDraft.trim();
		if (value && !skills.includes(value)) skills = [...skills, value];
		skillDraft = '';
	}
	function removeSkill(skill: string) {
		skills = skills.filter((item) => item !== skill);
	}
	async function downloadPdf() {
		const wasMobilePreviewHidden = window.matchMedia('(max-width: 1023px)').matches && !previewOpen;
		if (wasMobilePreviewHidden) {
			previewOpen = true;
			await tick();
		}

		window.print();
	}
	function handlePhoto(event: Event) {
		const input = event.currentTarget as HTMLInputElement;
		const file = input.files?.[0];
		if (!file) return;
		const reader = new FileReader();
		reader.onload = () => (profilePhoto = typeof reader.result === 'string' ? reader.result : '');
		reader.readAsDataURL(file);
	}
	function resetPhotoPosition() {
		photoZoom = 100;
		photoPositionX = 50;
		photoPositionY = 50;
	}
	function openPhotoCrop() {
		cropZoom = photoZoom;
		cropPositionX = photoPositionX;
		cropPositionY = photoPositionY;
		photoCropOpen = true;
	}
	function applyPhotoCrop() {
		if (!profilePhoto) return;
		const image = new Image();
		image.onload = () => {
			const zoom = cropZoom / 100;
			const outputSize = 600;
			const sourceSize = Math.min(image.naturalWidth, image.naturalHeight) / zoom;
			const sourceX = Math.max(
				0,
				Math.min(
					image.naturalWidth - sourceSize,
					(image.naturalWidth - sourceSize) * (cropPositionX / 100)
				)
			);
			const sourceY = Math.max(
				0,
				Math.min(
					image.naturalHeight - sourceSize,
					(image.naturalHeight - sourceSize) * (cropPositionY / 100)
				)
			);
			const canvas = document.createElement('canvas');
			canvas.width = outputSize;
			canvas.height = outputSize;
			const context = canvas.getContext('2d');
			context?.drawImage(
				image,
				sourceX,
				sourceY,
				sourceSize,
				sourceSize,
				0,
				0,
				outputSize,
				outputSize
			);
			profilePhoto = canvas.toDataURL('image/jpeg', 0.92);
			photoZoom = 100;
			photoPositionX = 50;
			photoPositionY = 50;
			photoCropOpen = false;
		};
		image.src = profilePhoto;
	}
	function handleCropWheel(event: WheelEvent) {
		event.preventDefault();
		cropZoom = Math.max(100, Math.min(220, cropZoom + (event.deltaY < 0 ? 8 : -8)));
	}
	function startCropDrag(event: PointerEvent) {
		cropDragging = true;
		cropDragStart = {
			x: event.clientX,
			y: event.clientY,
			positionX: cropPositionX,
			positionY: cropPositionY
		};
		(event.currentTarget as HTMLElement).setPointerCapture(event.pointerId);
	}
	function moveCropDrag(event: PointerEvent) {
		if (!cropDragging) return;
		cropPositionX = Math.max(
			0,
			Math.min(100, cropDragStart.positionX + ((event.clientX - cropDragStart.x) / 280) * 100)
		);
		cropPositionY = Math.max(
			0,
			Math.min(100, cropDragStart.positionY + ((event.clientY - cropDragStart.y) / 280) * 100)
		);
	}
	function endCropDrag() {
		cropDragging = false;
	}
	function handleCropKeyboard(event: KeyboardEvent) {
		if (event.key === '+' || event.key === '=') cropZoom = Math.min(220, cropZoom + 8);
		else if (event.key === '-') cropZoom = Math.max(100, cropZoom - 8);
		else if (event.key === 'ArrowLeft') cropPositionX = Math.max(0, cropPositionX - 2);
		else if (event.key === 'ArrowRight') cropPositionX = Math.min(100, cropPositionX + 2);
		else if (event.key === 'ArrowUp') cropPositionY = Math.max(0, cropPositionY - 2);
		else if (event.key === 'ArrowDown') cropPositionY = Math.min(100, cropPositionY + 2);
		else return;
		event.preventDefault();
	}
</script>

<svelte:head><title>Resumely – Resume Builder</title></svelte:head>

<div class="app">
	<header class="topbar print-hidden">
		<div class="topbar-inner">
			<div class="brand">
				<div class="brand-mark">R</div>
				<div class="brand-copy">
					<div class="brand-name">Resumely</div>
					<div class="tagline">Build your story. Get hired.</div>
				</div>
			</div>
			<div class="top-actions">
				<label class="sr-only" for="template-select">Resume template</label>
				<div class="template-select-wrap">
					<select id="template-select" class="template-select" bind:value={template}>
						{#each templates as option (option)}<option value={option}>
								{option === 'no-photo' ? 'No photo' : option.charAt(0).toUpperCase() + option.slice(1)}
							</option>{/each}
					</select>
					<Icon icon="mdi:chevron-down" class="template-select-icon" />
				</div>
				<button class="download-button" onclick={downloadPdf}>
					<Icon icon="mdi:download" /><span>Download PDF</span>
				</button>
			</div>
		</div>
	</header>

	<main class="workspace">
		<aside class="editor-shell print-hidden">
			<div class="mobile-section-bar">
				<button
					class="mobile-menu-button"
					aria-expanded={mobileMenuOpen}
					aria-controls="section-menu"
					onclick={() => (mobileMenuOpen = !mobileMenuOpen)}
				>
					<span aria-hidden="true">☰</span> Sections
				</button>
				<div class="mobile-section-actions">
					<span class="active-section">{activeSection}</span>
					<button
						type="button"
						class="preview-open-button"
						onclick={() => (previewOpen = true)}
					>
						<Icon icon="mdi:eye-outline" /><span>Preview</span>
					</button>
				</div>
			</div>
			{#if mobileMenuOpen}<button
					class="menu-backdrop"
					aria-label="Close sections menu"
					onclick={() => (mobileMenuOpen = false)}
				></button>{/if}
			<nav
				id="section-menu"
				class={['section-menu', { open: mobileMenuOpen }]}
				aria-label="Resume sections"
			>
				<div class="drawer-heading">
					<span>Resume sections</span><button
						aria-label="Close sections menu"
						onclick={() => (mobileMenuOpen = false)}
					>
						×
					</button>
				</div>
				{#each sections as section (section)}
					<button
						class={['section-button', { active: activeSection === section }]}
						aria-current={activeSection === section ? 'page' : undefined}
						onclick={() => selectSection(section)}
					>
						<span class="section-icon">
							{#if section === 'Personal'}
								<Icon icon="mdi:account-outline" />
							{:else if section === 'Summary'}
								<Icon icon="mdi:text-box-outline" />
							{:else if section === 'Experience'}
								<Icon icon="mdi:briefcase-outline" />
							{:else if section === 'Education'}
								<Icon icon="mdi:school-outline" />
							{:else if section === 'Skills'}
								<Icon icon="mdi:star-four-points-outline" />
							{:else if section === 'Projects'}
								<Icon icon="mdi:folder-multiple-outline" />
							{/if}
						</span>{section}
					</button>
				{/each}
			</nav>
			<div class="form-panel">
				{#if activeSection === 'Personal'}
					<div class="section-heading"><p>Personal details</p></div>
					<div class="personal-fields">
						<div class="photo-field full">
							{#if profilePhoto}
								<img
									class="photo-editor-preview"
									src={profilePhoto}
									alt="Profile preview"
									style={`object-position:${photoPositionX}% ${photoPositionY}%; transform:scale(${photoZoom / 100})`}
								/>
							{:else}
								<div class="photo-placeholder"><Icon icon="mdi:account-outline" /></div>
							{/if}
							<div>
								<strong>Profile photo</strong>
								<label class="photo-upload">
									<Icon icon="mdi:camera-outline" />Choose photo
									<input type="file" accept="image/*" onchange={handlePhoto} />
								</label>
								{#if profilePhoto}
									<div class="photo-actions">
										<button type="button" class="photo-crop" onclick={openPhotoCrop}>
											<Icon icon="mdi:tune-variant" />Adjust
										</button>
										<button
											type="button"
											class="photo-remove"
											onclick={() => {
												profilePhoto = '';
												resetPhotoPosition();
											}}
										>
											Remove
										</button>
									</div>
								{/if}
							</div>
						</div>
						<label class="field full">Full name<input placeholder="Aarav Sharma" bind:value={personal.name} /></label>
						<label class="field">
							Email address<input type="email" placeholder="aarav.sharma@gmail.com" bind:value={personal.email} />
						</label>
						<label class="field">Phone number<input placeholder="+91 98765 43210" bind:value={personal.phone} /></label>
						<div class="field full location-field">
							<label for="location-input">Location</label>
							<div class="location-autocomplete">
								<input
									id="location-input"
									placeholder="Search city, region, or country"
									autocomplete="off"
									role="combobox"
									aria-autocomplete="list"
									aria-expanded={locationDropdownOpen}
									aria-controls="location-suggestions"
									aria-activedescendant={
										activeLocationSuggestion >= 0
											? `location-option-${activeLocationSuggestion}`
											: undefined
									}
									bind:value={personal.address}
									oninput={searchLocations}
									onkeydown={handleLocationKeydown}
								/>
								{#if locationDropdownOpen}
									<div class="location-suggestions" id="location-suggestions">
										{#if locationSearchLoading}
											<p class="location-search-status" role="status">Searching locations…</p>
										{:else if locationSearchError}
											<p class="location-search-status" role="alert">{locationSearchError}</p>
										{/if}
										<div role="listbox" aria-label="Location suggestions">
											<button
												type="button"
												id="location-option-0"
												class={[
													'location-suggestion',
													{ active: activeLocationSuggestion === 0 }
												]}
												role="option"
												aria-selected={activeLocationSuggestion === 0}
												onmouseenter={() => (activeLocationSuggestion = 0)}
												onclick={() => chooseLocation(personal.address.trim())}
											>
												<Icon icon="mdi:plus" />
												<span>Add "{personal.address.trim()}"</span>
											</button>
											{#each locationSuggestions as suggestion, index (suggestion.label + suggestion.subtitle)}
												<button
													type="button"
													id={`location-option-${index + 1}`}
													class={[
														'location-suggestion',
														{ active: activeLocationSuggestion === index + 1 }
													]}
													role="option"
													aria-selected={activeLocationSuggestion === index + 1}
													onmouseenter={() => (activeLocationSuggestion = index + 1)}
													onclick={() =>
														chooseLocation(
															[suggestion.label, suggestion.subtitle].filter(Boolean).join(', ')
														)}
												>
													<Icon icon="mdi:map-marker-outline" />
													<span>
														<strong>{suggestion.label}</strong>
														{#if suggestion.subtitle}
															<small>{suggestion.subtitle}</small>
														{/if}
													</span>
												</button>
											{/each}
										</div>
										{#if !locationSearchLoading && !locationSearchError && !locationSuggestions.length}
											<p class="location-search-status">No matches found. You can add your typed location.</p>
										{/if}
									</div>
								{/if}
							</div>

						</div>
					</div>
				{:else if activeSection === 'Summary'}
					<div class="section-heading"><p>Profile</p></div>
					<label class="field">About you<textarea rows="8" placeholder="Product designer with 5 years of experience building user-focused digital products..." bind:value={summary}></textarea></label>
				{:else if activeSection === 'Experience'}
					<div class="section-heading with-action">
						<div><p>Career</p></div>
						<button class="add-button" onclick={addExperience}>+ Add</button>
					</div>
					{#each experiences as experience, i (i)}<div class="editor-card">
							<div class="card-title">
								<strong>{experience.role || 'New position'}</strong><button
									onclick={() => removeExperience(i)}
									aria-label="Remove experience"
								>
									×
								</button>
							</div>
							<div class="card-fields">
								<label class="field">Company<input placeholder="Infosys" bind:value={experience.company} /></label>
								<label class="field">
									Role<input placeholder="Senior Software Engineer" bind:value={experience.role} />
								</label>
								<label class="field full">
									Duration<input placeholder="Jun 2021 - Present" bind:value={experience.duration} />
								</label>
								<label class="field full">
									Description<textarea rows="4" placeholder="Led a team delivering scalable web applications for Indian and global clients..." bind:value={experience.description}></textarea>
								</label>
							</div>
						</div>{/each}
				{:else if activeSection === 'Education'}
					<div class="section-heading with-action">
						<div><p>Education</p></div>
						<button class="add-button" onclick={addEducation}>+ Add</button>
					</div>
					{#each education as item, i (i)}<div class="editor-card">
							<div class="card-title">
								<strong>{item.degree || item.fieldOfStudy || 'New education'}</strong><button
									onclick={() => removeEducation(i)}
									aria-label="Remove education"
								>
									×
								</button>
							</div>
							<div class="card-fields">
								<label class="field full">
									Degree<input placeholder="Bachelor of Technology" bind:value={item.degree} />
								</label>
								<label class="field full">
									Field of study<input placeholder="Computer Science" bind:value={item.fieldOfStudy} />
								</label>
								<label class="field">
									School<input placeholder="Boston University" bind:value={item.institution} />
								</label>
								<label class="field">
									Graduation year<input placeholder="2018" bind:value={item.year} />
								</label>
							</div>
						</div>{/each}
				{:else if activeSection === 'Skills'}
					<div class="section-heading"><p>Expertise</p></div>
					<div class="skill-entry">
						<input
							class="modern-input"
							placeholder="JavaScript"
							bind:value={skillDraft}
							onkeydown={(e) => e.key === 'Enter' && addSkill()}
						/><button class="skill-add" onclick={addSkill}>Add</button>
					</div>
					<div class="skill-list">
						{#each skills as skill (skill)}<span>
								{skill}<button onclick={() => removeSkill(skill)}>×</button>
							</span>{/each}
					</div>
				{:else}
					<div class="section-heading with-action">
						<div><p>Selected work</p></div>
						<button class="add-button" onclick={addProject}>+ Add</button>
					</div>
					{#each projects as project, i (i)}<div class="editor-card">
							<div class="card-title">
								<strong>{project.name || 'New project'}</strong><button
									onclick={() => removeProject(i)}
									aria-label="Remove project"
								>
									×
								</button>
							</div>
							<div class="project-fields">
								<label class="field">Project name<input placeholder="Digital India Portal" bind:value={project.name} /></label><label
									class="field"
								>
									Link<input placeholder="github.com/aarav/project" bind:value={project.link} />
								</label><label class="field">
									Description<textarea rows="4" placeholder="Built a citizen services dashboard for a government hackathon..." bind:value={project.description}></textarea>
								</label>
							</div>
						</div>{/each}
				{/if}
			</div>
		</aside>

		{#if previewOpen}<button
				type="button"
				class="preview-backdrop"
				aria-label="Close live preview"
				onclick={() => (previewOpen = false)}
			></button>{/if}
		<section class={['preview-area', { 'preview-open': previewOpen }]}>
			<div class="preview-label">
				<span>Live preview</span>
				<div class="preview-label-actions">
					<span class="saved">All changes saved</span>
					<button
						type="button"
						class="preview-close-button"
						aria-label="Close live preview"
						onclick={() => (previewOpen = false)}
					>
						<Icon icon="mdi:close" />
					</button>
				</div>
			</div>
			<div id="resume-preview" class={`resume template-${template}`}>
				<header class="resume-header">
					{#if profilePhoto && template !== 'no-photo'}
						<img
							class="resume-photo"
							src={profilePhoto}
							alt="Profile"
							style={`object-position:${photoPositionX}% ${photoPositionY}%; transform:scale(${photoZoom / 100})`}
						/>
					{/if}
					<div>
						<h2>{personal.name || 'Your name'}</h2>
						<div class="resume-contact">
							{#if personal.email}
								<span><Icon icon="mdi:email-outline" /><span>{personal.email}</span></span>
							{/if}
							{#if personal.phone}
								<span><Icon icon="mdi:phone-outline" /><span>{personal.phone}</span></span>
							{/if}
							{#if personal.address}
								<span><Icon icon="mdi:map-marker-outline" /><span>{personal.address}</span></span>
							{/if}
						</div>
					</div>
				</header>
				{#if summary}<section>
						<h3>About</h3>
						<p>{summary}</p>
					</section>{/if}
				{#if experiences.some((item) => item.company || item.role)}<section>
						<h3>Experience</h3>
						{#each experiences as item, i (i)}{#if item.company || item.role}<div
									class="resume-item"
								>
									<div class="resume-row">
										<strong>{item.role}</strong><span>{item.duration}</span>
									</div>
									<div class="company">{item.company}</div>
									<p>{item.description}</p>
								</div>{/if}{/each}
					</section>{/if}
				{#if education.some((item) => item.degree || item.fieldOfStudy || item.institution)}<section>
						<h3>Education</h3>
						{#each education as item, i (i)}{#if item.degree || item.fieldOfStudy || item.institution}<div
									class="resume-item"
								>
									<div class="resume-row">
										<strong>
											{item.degree}{#if item.degree && item.fieldOfStudy} in {/if}{item.fieldOfStudy}
										</strong><span>{item.year}</span>
									</div>
									<div class="company">{item.institution}</div>
								</div>{/if}{/each}
					</section>{/if}
				{#if skills.length}<section>
						<h3>Skills</h3>
						<div class="resume-skills">
							{#each skills as skill (skill)}<span>{skill}</span>{/each}
						</div>
					</section>{/if}
				{#if projects.some((item) => item.name)}<section>
						<h3>Projects</h3>
						{#each projects as item, i (i)}{#if item.name}<div class="resume-item">
									<div class="resume-row"><strong>{item.name}</strong><span>{item.link}</span></div>
									<p>{item.description}</p>
								</div>{/if}{/each}
					</section>{/if}
			</div>
		</section>
	</main>
</div>

{#if photoCropOpen}
	<div class="crop-modal-backdrop" role="presentation">
		<div class="crop-modal" role="dialog" aria-modal="true" aria-labelledby="crop-title">
			<div class="crop-modal-heading">
				<div>
					<p>Profile photo</p>
					<h2 id="crop-title">Adjust photo</h2>
				</div>
				<button
					type="button"
					aria-label="Close adjust dialog"
					onclick={() => (photoCropOpen = false)}
				>
					<Icon icon="mdi:close" />
				</button>
			</div>
			<div
				class="crop-preview"
				onwheel={handleCropWheel}
				onpointerdown={startCropDrag}
				onpointermove={moveCropDrag}
				onpointerup={endCropDrag}
				onpointercancel={endCropDrag}
				onkeydown={handleCropKeyboard}
				role="button"
				tabindex="0"
				aria-label="Drag to reposition photo and scroll to zoom"
			>
				<img
					src={profilePhoto}
					alt=""
					draggable="false"
					style={`object-position:${cropPositionX}% ${cropPositionY}%; transform:scale(${cropZoom / 100})`}
				/>
			</div>
			<p class="crop-help">Scroll to zoom · Drag to reposition</p>
			<div class="crop-actions">
				<button type="button" class="crop-cancel" onclick={() => (photoCropOpen = false)}>
					Cancel
				</button>
				<button type="button" class="crop-apply" onclick={applyPhotoCrop}>Apply adjustment</button>
			</div>
		</div>
	</div>
{/if}
