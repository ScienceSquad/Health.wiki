    public void openAssociatedModule(SuggestionModule.AssociatedModule module) {
		FragmentTransaction transaction;
		switch (module) {
			case NUTRITION:
				transaction = getFragmentManager().beginTransaction();
				new NutritionFragment().open(transaction, R.id.drawer_layout).commit();
				return;
			case OVERVIEW:
				transaction = getFragmentManager().beginTransaction();
				new OverviewFragment().open(transaction, R.id.drawer_layout).commit();
				return;
			case PRESCRIPTIONS:
				transaction = getFragmentManager().beginTransaction();
				new PrescriptionFragment().open(transaction, R.id.drawer_layout).commit();
				return;
			case RUN:
				transaction = getFragmentManager().beginTransaction();
				new RunFragment().open(transaction, R.id.drawer_layout).commit();
				return;
			case SLEEP:
				transaction = getFragmentManager().beginTransaction();
				new SleepFragment().open(transaction, R.id.drawer_layout).commit();
				return;
			case STEPS:
				transaction = getFragmentManager().beginTransaction();
				new StepsFragment().open(transaction, R.id.drawer_layout).commit();
				return;
			case WORKOUT:
				transaction = getFragmentManager().beginTransaction();
				new WorkoutFragment().open(transaction, R.id.drawer_layout).commit();
				return;
			default:
		}
	}





        suggestionsView.setOnItemSelectedListener((item) -> {
            SuggestionModule suggestionModule = Module.of(SuggestionModule.class);
            SuggestionModule.AssociatedModule associatedModule = suggestionModule.stringToModule(item.getModule());
                openAssociatedModule(associatedModule);
            });